# Dời/đổi IP mon Ceph trong OpenStack ⇒ VM hard reboot hoặc soft reboot trỏ vào mon đã chết

> **Môi trường:** OpenStack 2025.1 · Kolla-Ansible 21.x · Ubuntu 24.04 · Ceph Squid 19.2 (cephadm) · HCI · Pacemaker + Masakari · **Mức độ:** cao · **Gặp lần đầu:** 12/2026

Bài này ghi lại một lần dời cả 5 mon (và 2 mgr) sang 5 node khác trên cụm 24 compute, khoảng 800 volume RBD đang gắn.

Ví dụ dùng trong bài:

- mon cũ: `10.0.0.21`–`10.0.0.25`
- mon mới: `10.0.0.26`–`10.0.0.30`
- control: `10.0.0.11`–`10.0.0.13`

## Triệu chứng

Điểm nguy hiểm: **ngay sau khi dời mon, mọi thứ trông bình thường**. VM đang chạy không sao, vì librbd theo dõi monmap sống. Lỗi chỉ nổ về sau:

- Hard reboot, start VM đang tắt, reboot host, resume: VM không mở được đĩa.
- Soft reboot (`server reboot` không `--hard`, nút Soft Reboot trên Horizon): VM treo khoảng **5 phút**, rồi Nova log `Failed to soft reboot instance. Trying hard reboot` mới lên. Đo trên VM test: **5 phút 15 giây** (hết `client_mount_timeout` 300 s).

Reboot từ bên trong guest không dính, vì tiến trình QEMU được giữ nguyên.

## Nguyên nhân gốc

IP mon được lưu ở **3 lớp độc lập**. Đổi một lớp không làm đổi hai lớp còn lại.

| Lớp | Nằm ở đâu | Ai đọc | Tự làm mới khi nào |
|---|---|---|---|
| (a) `ceph.conf` | `/etc/kolla/config/{nova,cinder,glance}/ceph.conf`, `/etc/ceph/` trên host | Container dịch vụ: VM mới, attach mới, migrate | Không, phải `reconfigure` |
| (b) `connection_info` | `nova.block_device_mapping` và `cinder.volume_attachment` | Hard reboot, start, resume (Nova dựng XML từ đây) | Live/cold migrate, evacuate, unshelve, attach mới |
| (c) XML lưu của libvirt | `virsh dumpxml --inactive` trên compute | **Soft reboot** | Hard reboot, start, migrate |

Giải thích lớp (b): Nova lưu danh sách mon **lúc attach**. `_hard_reboot` dựng XML từ `block_device_info`, lấy `source_hosts = connection_info['data']['hosts']` (`nova/virt/libvirt/volume/net.py`). Trong lần này, 100 % bản ghi RBD (795 BDM) vẫn giữ 5 mon cũ.

Giải thích lớp (c): soft reboot = shutdown + `guest.launch()` **chính bản XML lưu**. Sửa BDM xong, XML lưu vẫn giữ mon cũ (776/776 domain lúc kiểm).

## Cách kiểm tra

```bash
# (a) client đang trỏ mon nào
ceph mon dump
grep -r mon_host /etc/kolla/config/*/ceph.conf /etc/ceph/ceph.conf

# (b) đếm bản ghi còn IP cũ (chạy trên control có container mariadb, $PW = database_password)
docker exec mariadb mysql -uroot -p"$PW" -N -e "
  SELECT COUNT(*) FROM nova.block_device_mapping WHERE deleted=0 AND connection_info LIKE '%10.0.0.21%';
  SELECT COUNT(*) FROM cinder.volume_attachment  WHERE deleted=0 AND connection_info LIKE '%10.0.0.21%';"

# (c) XML lưu trên từng compute
for u in $(docker exec nova_libvirt virsh list --all --uuid); do
  docker exec nova_libvirt virsh dumpxml --inactive "$u" | grep -q "name='10.0.0.21'" && echo "$u"
done
```

## Cách sửa — thứ tự an toàn

Nguyên tắc: **giữ ít nhất một mon ở IP cũ cho tới khi cả 3 lớp đã sang IP mới**. Còn một mon cũ sống thì client dùng cấu hình cũ vẫn lấy được monmap mới.

### 0. Chuẩn bị

- Sao lưu `ceph.conf`, `ceph orch ls --export`, monmap, và hai bảng `block_device_mapping`, `volume_attachment`.
- Chọn chỗ đặt mon mới. Kiểm % trống của `/` (cảnh báo `MON_DISK_LOW` tính theo % trống).

```bash
ceph orch ls --export > orch-before.yaml
ceph mon getmap -o monmap.before
```

### 1. Đổi từng mon một

Placement tường minh, mỗi lần thay đúng 1 host, đợi quorum đủ 5 rồi mới đi tiếp. Nên cách nhau ít nhất 1 phút.

```bash
ceph orch apply mon --placement="compute02 compute03 compute04 compute05 compute06"
ceph quorum_status -f json | jq '.quorum_names'   # đủ 5, có compute06, không còn compute01
```

Gate tự động (rút gọn):

```bash
#!/bin/bash
# monstep.sh "<placement>" <host_vao> <host_ra>
PL="$1"; IN="$2"; OUT="$3"
ceph orch apply mon --placement="$PL" || exit 1
for i in $(seq 1 60); do
  sleep 10
  Q=$(ceph quorum_status -f json | jq -r '.quorum_names|sort|join(",")')
  N=$(ceph mon dump -f json 2>/dev/null | jq '.mons|length')
  if echo ",$Q," | grep -q ",$IN," && ! ceph mon dump 2>/dev/null | grep -q "mon.$OUT$" \
     && [ "$N" = 5 ] && [ "$(echo $Q | tr , '\n' | wc -l)" = 5 ]; then
    echo "OK quorum=$Q"; exit 0
  fi
done
echo TIMEOUT; ceph -s; exit 1
```

Đã gặp trong lúc làm:

- Một mon cũ crash một lần khi gỡ rank (`ceph_assert` trong `MonMap::get_name`). Nó tự lên lại.
- Có lần cephadm gỡ mon cũ **trước** khi thêm mon mới (monmap còn 4 trong khoảng 2 phút). Đừng gộp nhiều thay đổi vào một lần apply.

Mgr, Grafana và label `_admin` dời tương tự. **Đọc [bẫy gỡ label `_admin`](go-label-admin-cephadm-mat-keyring-admin.md) trước khi gỡ.**

```bash
ceph orch apply mgr --placement="compute06 compute08"
ceph mgr fail                                   # nếu active còn ở node cũ
ceph orch host label add compute06 _admin       # thêm trước, gỡ sau
```

Giữ lại một mon cũ. Ví dụ tạm chạy 6 mon (5 mới + 1 cũ).

### 2. Lớp (a): phân phối `ceph.conf` mới

```bash
ceph config generate-minimal-conf
# ghi vào /etc/kolla/config/{nova,cinder,glance}/ceph.conf và /etc/ceph/ceph.conf trên 3 control + mọi compute
kolla-ansible reconfigure -i /etc/kolla/multinode --tags nova,cinder --limit compute01
kolla-ansible reconfigure -i /etc/kolla/multinode --tags glance --limit control01
```

- Compute làm cuốn chiếu từng node, bật Pacemaker maintenance trước, tắt sau. Cuốn chiếu lâu thì có thể bật `pcs property set maintenance-mode=true` cả cụm; nhớ tắt khi xong. Trong lúc đó không node nào được fence.
- Kiểm kết quả bằng cách **kết nối RADOS thật trong container**, không chỉ `grep`:

```bash
docker exec nova_compute python3 -c "import rados;c=rados.Rados(conffile='/etc/ceph/ceph.conf',rados_id='cinder');c.connect(timeout=15);print(c.get_fsid());c.shutdown()"
```

- `reconfigure --tags cinder` chỉ restart `cinder_volume`. `cinder_backup` dùng cluster riêng thì không đổi config.
- Soát client ngoài Kolla: mount krbd trên host, agent snapshot/backup tự viết, job Prometheus scrape mgr `:9283`, backend HAProxy của Ceph dashboard.

### 3. Lớp (b): sửa `connection_info` trong DB

Với VM **đã tắt**, có lệnh chính thống `nova-manage volume_attachment refresh`. Lệnh này từ chối VM đang chạy (`must be stopped`). Với hàng trăm VM đang chạy, chúng tôi sửa thẳng JSON trong DB. Đây là can thiệp ngoài API: **sao lưu 2 bảng trước** và thử trên VM test.

Chú ý định dạng khác nhau: Nova bọc trong `data.hosts`; Cinder `volume_attachment` để **phẳng** (`hosts` ở cấp gốc).

```python
#!/usr/bin/env python3
# fix-bdm-monhosts.py (rút gọn) — mặc định DRY-RUN, thêm --apply để ghi
import base64, json, subprocess, sys

NEW = ["10.0.0.26", "10.0.0.27", "10.0.0.28", "10.0.0.29", "10.0.0.30"]
PORTS = ["6789"] * len(NEW)
APPLY = "--apply" in sys.argv
PW = next(l.split(":", 1)[1].strip().strip('"') for l in open("/etc/kolla/passwords.yml")
          if l.startswith("database_password"))

def sql(q):
    r = subprocess.run(["docker", "exec", "-i", "mariadb", "mysql", "-uroot", f"-p{PW}", "-N", "-B"],
                       input=q, capture_output=True, text=True, check=True)
    return [l.split("\t") for l in r.stdout.splitlines() if l]

def b64(s):
    return base64.b64encode(s.encode()).decode()

def fix(text):
    ci = json.loads(text)
    if ci.get("driver_volume_type") != "rbd":
        return None
    data = ci["data"] if isinstance(ci.get("data"), dict) else ci   # nova | cinder
    if "hosts" not in data or (data["hosts"] == NEW and data.get("ports") == PORTS):
        return None
    data["hosts"], data["ports"] = NEW, PORTS
    return json.dumps(ci)

for table in ("nova.block_device_mapping", "cinder.volume_attachment"):
    n = 0
    for rid, enc in sql(f"SELECT id, TO_BASE64(connection_info) FROM {table} "
                        "WHERE deleted=0 AND connection_info LIKE '%rbd%';"):
        old = base64.b64decode(enc.replace("\\n", "")).decode()
        new = fix(old)
        if new is None:
            continue
        if APPLY:  # khoá lạc quan: bản ghi vừa đổi thì bỏ qua, không ghi đè
            res = sql(f"UPDATE {table} SET connection_info=FROM_BASE64('{b64(new)}') "
                      f"WHERE id='{rid}' AND connection_info=FROM_BASE64('{b64(old)}'); SELECT ROW_COUNT();")
            if res[-1][0] != "1":
                print("SKIP", table, rid); continue
        n += 1
    print("APPLY" if APPLY else "DRY-RUN", table, n)
```

Script idempotent. Chạy lại một lần nữa sau khi cuốn chiếu xong, vì attachment tạo giữa chừng có thể vẫn mang IP cũ.

Kiểm trên 1 VM test trước: sửa BDM → hard reboot, stop/start → XML chỉ còn mon mới, guest boot bình thường.

### 4. Lớp (c): ghi lại XML lưu của libvirt

Chỉ `virsh define`, tức cấu hình cho lần khởi động sau. VM đang chạy không bị đụng, không downtime. Chạy trên từng compute:

```python
#!/usr/bin/env python3
# fix-libvirt-monhosts.py (rút gọn) — mặc định DRY-RUN, thêm --apply để ghi
import os, re, subprocess, sys

NEW = ["10.0.0.26", "10.0.0.27", "10.0.0.28", "10.0.0.29", "10.0.0.30"]
OLD = {"10.0.0.21", "10.0.0.22", "10.0.0.23", "10.0.0.24", "10.0.0.25"}
BACKUP = "/root/backup-monhost-xml"
APPLY = "--apply" in sys.argv
SRC = re.compile(r"(?P<open>[ \t]*<source protocol='rbd'[^>]*>\n)"
                 r"(?P<hosts>(?:[ \t]*<host [^>]*/>\n)+)(?P<close>[ \t]*</source>)")
HOST = re.compile(r"<host name='([^']+)' port='\d+'/>")

def virsh(*a, stdin=None):
    return subprocess.run(["docker", "exec", "-i", "nova_libvirt", "virsh", *a],
                          input=stdin, capture_output=True, text=True)

def sub(m):
    ips = HOST.findall(m["hosts"])
    if ips == NEW or not set(ips) <= OLD | set(NEW):   # đã đúng, hoặc có host lạ
        return m[0]
    ind = re.match(r"[ \t]*", m["hosts"])[0]
    return m["open"] + "".join(f"{ind}<host name='{h}' port='6789'/>\n" for h in NEW) + m["close"]

os.makedirs(BACKUP, mode=0o700, exist_ok=True)
for u in virsh("list", "--all", "--uuid").stdout.split():
    r = virsh("dumpxml", "--inactive", "--security-info", u)
    if r.returncode:
        print("LOI dumpxml", u); continue
    new = SRC.sub(sub, r.stdout)
    if new == r.stdout:
        continue
    if not APPLY:
        print("se sua", u); continue
    state = virsh("domstate", u).stdout.strip()
    if state not in ("running", "shut off"):
        print("SKIP", u, state); continue
    if state == "running":            # domjobinfo trên VM TẮT báo lỗi — chỉ kiểm VM chạy
        job = virsh("domjobinfo", u)
        if job.returncode or "None" not in job.stdout.strip().splitlines()[0]:
            print("SKIP dang co job", u); continue
    path = f"{BACKUP}/{u}.xml"
    if not os.path.exists(path):      # giữ bản GỐC, không ghi đè khi chạy lại
        with open(os.open(path, os.O_WRONLY | os.O_CREAT, 0o600), "w") as f:
            f.write(r.stdout)
    d = virsh("define", "/dev/stdin", stdin=new)
    print("da sua" if d.returncode == 0 else "LOI define", u)
```

- Trước mỗi node, loại các instance đang có `task_state` trong Nova DB, để không `define` đè lúc Nova đang thao tác:

```sql
SELECT uuid FROM nova.instances WHERE deleted=0 AND task_state IS NOT NULL;
```

- Config-drive trên RBD (`vms/<instance-uuid>_disk.config`) cũng là `<source protocol='rbd'>`, được thay cùng.
- XML **đang chạy** vẫn ghi mon cũ. Vô hại, và không sửa được nếu không khởi động lại.
- Rollback một domain: `docker exec -i nova_libvirt virsh define /dev/stdin < /root/backup-monhost-xml/<instance-uuid>.xml`

Kết quả: 775 domain được `define`, 0 domain còn mon cũ trong XML lưu. Soft reboot VM test còn **17 giây**.

### 5. Gỡ mon cũ cuối cùng

Chỉ làm khi các phép kiểm ở lớp (a), (b), (c) đều ra 0.

```bash
ceph orch apply mon --placement="compute06 compute07 compute08 compute09 compute10"
```

Sau đó: start/stop một VM test, soft reboot nó, attach một volume.

## Phòng tránh / bài học

- Đổi mon là thay đổi **3 lớp**: `ceph.conf` · BDM + `volume_attachment` · XML lưu libvirt.
- Test đủ cả **soft reboot**, hard reboot, stop/start. Chỉ test hard reboot sẽ bỏ sót lớp (c). Chúng tôi đã sót đúng như vậy, một ngày sau mới phát hiện.
- Gỡ label `_admin` có thể xoá keyring admin và đẩy HA tới sát ngưỡng fence.
- Mỗi lần mon bầu lại có thể gây một nhịp timeout ở probe RBD của HA trên vài node. Đổi từng mon một.
