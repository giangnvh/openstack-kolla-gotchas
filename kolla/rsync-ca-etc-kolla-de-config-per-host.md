# Container `Up` mà không ai tới được ⇒ `rsync` cả `/etc/kolla` đè config per-host

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · Placement/Valkey/Galera/OVN · **Mức độ:** cao · **Gặp lần đầu:** 09/2026

## Triệu chứng
- `placement_api` trên control02/03 chết 10 ngày, HAProxy 2/3 backend DOWN, placement đơn điểm ở control01.
- Cụm Valkey còn 1 node suốt hơn 2 tháng, sentinel vẫn báo `OK 3 usable Sentinels`.
- Grafana control03 rớt khỏi HAProxy.
- Sau một lần reboot, MariaDB kẹt `NON-PRIMARY`.

## Nguyên nhân gốc
Script đồng bộ dự phòng chạy `rsync -avz /etc/kolla/` từ control01 sang control02/03. Trong đó có config kolla **render riêng cho từng host** (bind address, `wsrep_node_address`, `cluster-local-addr`, `replicaof`).

Vì `net.ipv4.ip_nonlocal_bind=1`, bind vào IP của máy khác vẫn **thành công**: tiến trình sống, container `Up`, không một dòng lỗi.

| Config bị đè | Hậu quả |
|---|---|
| `placement-api-uwsgi.ini` → `http` | placement_api chết |
| `valkey.conf` → `bind`, **mất dòng `replicaof`** | node phụ thành master rời cụm (template chỉ sinh `replicaof` cho node phụ) |
| `grafana.ini` → `http_addr` | rớt khỏi HAProxy |
| `ovn-{nb,sb}-db/config.json` → `cluster-local-addr` | vẫn chạy (raft đọc địa chỉ từ DB), nhưng nổ khi dựng lại file DB lúc recovery |
| `mariadb/galera.cnf` | chạy bằng config cũ trong RAM; nổ ở lần restart sau |

Với Galera, log sau reboot:
```
WSREP: (..., 'tcp://10.0.0.11:4567') listening at tcp://10.0.0.11:4567     <- IP của control01
WSREP: No nodes coming from primary view, primary view is not possible
WSREP: Failed to establish connection: Network is unreachable              <- lặp mỗi giây
```
"Network is unreachable" là do gcomm đi ra bằng IP nguồn của control01. Nếu một node nữa mang cùng lỗi mà restart thì mất quorum.

## Cách kiểm tra
Dấu vân tay: **mtime trùng tới nanosecond** giữa các node. Kolla render tại chỗ thì lệch vài chục ms.
```bash
for f in placement-api/placement-api-uwsgi.ini valkey-server/valkey.conf grafana/grafana.ini mariadb/galera.cnf; do
  echo "== $f"; for h in 11 12 13; do ssh root@10.0.0.$h "stat -c '%y  %n' /etc/kolla/$f"; done
done
```
Dương tính giả cần biết: `keystone-fernet/fernet-push.sh` chỉ chứa IP của **hai node kia**; `haproxy/services.d/*.cfg`, `corosync.conf`, inventory liệt kê cả 3 node là đúng.

## Cách sửa
Để kolla tự render lại, có `--limit` (không `--limit` sẽ restart cả node đang lành, mà với placement đó có thể là node duy nhất còn phục vụ):

```bash
kolla-ansible genconfig -i /etc/kolla/multinode --limit control02,control03 --tags mariadb,nova
ssh root@10.0.0.13 "grep -E '^(bind-address|wsrep_node_address)' /etc/kolla/mariadb/galera.cnf"
ssh root@10.0.0.13 docker restart mariadb     # chỉ node đang kẹt; node đang SYNCED không restart
```
Các service khác: `kolla-ansible reconfigure -i /etc/kolla/multinode --tags <role> --limit <node>`.

## Phòng tránh / bài học
Đồng bộ theo **danh sách trắng**, chỉ nguồn do người soạn:

```bash
KOLLA_FILES=(globals.yml passwords.yml multinode clouds.yaml admin-openrc.sh)
KOLLA_DIRS=(config certificates host_vars)
for ip in 10.0.0.12 10.0.0.13; do
  for f in "${KOLLA_FILES[@]}"; do [[ -e /etc/kolla/$f ]] && rsync -avz "/etc/kolla/$f" "root@$ip:/etc/kolla/$f"; done
  for d in "${KOLLA_DIRS[@]}"; do [[ -d /etc/kolla/$d ]] && rsync -avz "/etc/kolla/$d/" "root@$ip:/etc/kolla/$d/"; done
done
```
Sau mỗi lần sync, tự động **hậu kiểm**: mọi `*-uwsgi.ini`, `valkey.conf` (`bind` và `replicaof`), `grafana.ini`, `ovn-*-db/config.json`, `galera.cnf`, `nova-scheduler/nova.conf` (`my_ip`) trên node đích phải mang IP của chính nó; sai thì exit 1.
