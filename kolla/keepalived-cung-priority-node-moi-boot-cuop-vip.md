# Node control vừa boot cướp VIP của master lành ⇒ cùng `priority 1` + VRRP multicast

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · HAProxy/Keepalived · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng
- Reboot control03: nó chiếm VIP của control01 đang chạy tốt, dù cấu hình có `nopreempt`.
- Sau đó `cinder-scheduler` trên node mất VIP báo `down` (`report_state run outlasted interval by 939 sec`).

| Giây | Sự kiện |
|---|---|
| +0 → +10 | LACP `bond0` của node mới boot flap 3 lần |
| +28 | vào BACKUP |
| +32 | 4 s không nghe advert (= `master_down_interval`) → tự lên MASTER, bắn GARP |
| +38 | master cũ nhận advert: `same priority 1 but higher IP address than ours` → **nhường** |

## Nguyên nhân gốc
1. **Multicast nghẽn khoảng 10 s sau khi LACP lên** (IGMP snooping chưa học lại port), unicast vẫn chạy, nên hai node cùng tưởng mình là master.
2. **Cùng priority**: VRRP phân thắng bằng IP cao hơn. `nopreempt` chỉ chặn node priority cao quay lại cướp, không áp dụng cho ca hai master phân thắng.

**Hậu quả phụ: socket mồ côi treo 15 phút.** Service trên node giữ VIP nối tới VIP bằng socket có **địa chỉ nguồn = VIP**. VIP dời đi, gói mang src VIP bị drop, không RST, treo tới hết `tcp_retries2` (~15 phút). Đo thật: một node có **437 socket** như vậy (105 tới `:3306`).

## Cách kiểm tra
```bash
docker logs keepalived 2>&1 | tail -30
timeout 6 tcpdump -i bond0.70 -c 4 -nn vrrp
ss -tn state established src 10.0.0.10 | wc -l
```

## Cách sửa
- `keepalived_traffic_mode: "unicast"` trong `globals.yml`.
- Nếu dùng `keepalived.conf` custom: priority khác nhau theo thứ tự `[loadbalancer]` (`{{ 100 - index*10 }}` → 100/90/80), thêm `unicast_src_ip` + `unicast_peer` (chép khối Jinja từ template `keepalived.conf.j2` của kolla). Giữ `nopreempt`.

Áp không mất VIP:
```bash
kolla-ansible genconfig -i /etc/kolla/multinode -t loadbalancer      # chỉ render, không restart
ssh root@10.0.0.11 docker restart keepalived; ssh root@10.0.0.12 docker restart keepalived   # ví dụ VIP đang ở .13
# đợi "Entering MASTER STATE" ở node priority cao nhất, rồi:
ssh root@10.0.0.13 docker restart keepalived
ssh root@10.0.0.13 'ss -K state established src 10.0.0.10; ss -K state established src 203.0.113.10'
```
Restart 2 node BACKUP trước, node giữ VIP sau. Node multicast cũ không nghe advert unicast nên khoảng 20 s sau sẽ có hai master: restart **ngay** node master cũ. Cửa sổ hai master đo được khoảng 4 s.

## Phòng tránh / bài học
- Multicast và unicast **không tương thích**: đổi cả 3 node trong một lần.
- Dời VIP có chủ đích thì luôn `ss -K ... src <VIP>` trên node cũ.
