# Đổi MTU trên node đang chạy ⇒ NIC reinit, bond mất link, Pacemaker fence node

> **Môi trường:** OpenStack HCI · bond LACP 10G · Pacemaker remote + IPMI fence · Ceph · **Mức độ:** cao · **Gặp lần đầu:** 06/2026

## Triệu chứng
Set MTU thẳng lên `bond0` hoặc `netplan apply`: link bond mất vài giây, `pacemaker_remote` lost, node bị fence IPMI. Cùng cơ chế với đổi ring buffer bằng `ethtool -G` (từng khiến 3 node bị reboot, Ceph degraded 34%).

## Nguyên nhân gốc
`ixgbe`/`mlx4` **reset adapter** khi MTU đổi, link bounce khoảng 1–3 giây. Set MTU lên `bond0` thì kernel đẩy xuống **cả hai** slave gần như cùng lúc.

## Cách kiểm tra
```bash
grep -E "MII Status|Aggregator ID" /proc/net/bonding/bond0
ping -M do -s 8972 -c 3 <ip-peer-tren-VLAN-jumbo>     # 8972 + 28 = 9000
ping -M do -s 1472 -c 3 <ip-peer-tren-VLAN-jumbo>     # đối chứng 1500
```

## Cách sửa (quy trình đổi an toàn)
1. Chặn fence trước. `on_maintenance` của Masakari **không** chặn fence.
```bash
docker exec hacluster_pacemaker pcs node maintenance <node>
ceph osd set noout && ceph osd set norebalance
```
2. Set **từng slave một**, chờ LACP hội tụ giữa hai lần (`A`, `B` là 2 NIC member của `bond0`):
```bash
ip link set dev $A mtu 9000; sleep 5
grep -E "MII Status|Aggregator ID" /proc/net/bonding/bond0
ip link set dev $B mtu 9000; sleep 5
ip link set dev bond0    mtu 9000     # no-op với slave nên không reinit lần hai
ip link set dev bond0.90 mtu 9000; ip link set dev bond0.80 mtu 9000
```
3. Verify rồi mới gỡ maintenance:
```bash
docker exec hacluster_pacemaker pcs resource cleanup <node>
docker exec hacluster_pacemaker pcs node unmaintenance <node>
ceph osd unset norebalance && ceph osd unset noout
```

Rollback (không cần reboot):
```bash
ip link set dev bond0.80 mtu 1500; ip link set dev bond0.90 mtu 1500; ip link set dev bond0 mtu 1500
ip link set dev $A mtu 1500; sleep 5; ip link set dev $B mtu 1500
```

## Phòng tránh / bài học
- **Không `netplan apply`** trên node đang chạy. File netplan chỉ để persist qua reboot; kiểm cú pháp bằng `netplan generate --root-dir /tmp/npchk`.
- Interface là port của OVS (`br-ex`, `br-ex2`) thì không nâng MTU theo kiểu này.
- Playbook render netplan phải có `mtu`, nếu không node join sau sẽ lên 1500 giữa cụm 9000. TCP vẫn chạy nên không ai phát hiện.
- Trước khi làm, chứng minh switch thật sự cho jumbo trên 2 node **không mang OSD**. Switch chưa bật jumbo mà hai node đã 9000 thì gói lớn mất im lặng, OSD peering treo.
- Chờ LACP hội tụ 15–20 giây rồi mới test. `8972 fail + 1472 OK` = switch không cho jumbo; **cả hai fail** = link chưa hội tụ.
- Mixed MTU giữa chừng an toàn với Ceph (TCP thoả thuận MSS theo chiều nhỏ hơn).
- Kết quả đo sau khi áp 8 node: ma trận jumbo 56/56 cặp OK, RTT 0,18–0,60 ms, không node nào bị fence.
