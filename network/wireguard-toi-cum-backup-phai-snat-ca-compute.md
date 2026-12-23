# Tunnel tới cụm Ceph backup: Prometheus xanh mà volume backup vẫn chết ⇒ quên đường đi của compute

> **Môi trường:** OpenStack 2025.1 · Kolla-Ansible · mô hình HCI · WireGuard · cụm Ceph backup ở DC khác · **Mức độ:** cao · **Gặp lần đầu:** 09/2026

## Triệu chứng
Dựng WireGuard trên 3 control, target Prometheus của cụm backup lên đủ, nhưng Cinder backup vẫn không chạy.

## Nguyên nhân gốc
- `cinder_backup` chạy trên **compute**, không phải control (inventory `[cinder-backup:children] → storage`, mà trong HCI `storage` là compute).
- Compute không có IP public, default route đi qua control01. Gói giữ source `10.0.0.x` bị hub **drop** vì không khớp `AllowedIPs` của peer. WireGuard dùng `AllowedIPs` làm cả bộ lọc chiều vào.

## Cách kiểm tra
Từ chính compute chạy `cinder_backup`, thử kết nối tới mon của cụm backup (timeout ≥ 10 s, thử lặp lại — vài kết nối đầu qua tunnel có thể chậm 7–10 s):
```bash
timeout 10 bash -c '</dev/tcp/172.16.0.42/3300' && echo OK
ip route get 172.16.0.42
```

## Cách sửa
Cần hai lớp SNAT:

| Lớp | Ở đâu | Luật |
|---|---|---|
| 1 | control01/02/03 | `-s 10.0.0.0/24 -d 172.16.0.0/24 -o wg0 -j MASQUERADE` |
| 2 | hub phía DC backup (`backup01`) | `-s 10.0.3.0/24 -d 172.16.0.0/24 -j MASQUERADE` (`10.0.3.0/24` là dải tunnel) |

Lớp 2 giúp các node backup còn lại và router không phải thêm route ngược. Ceph client chỉ mở kết nối đi ra nên SNAT hợp lệ.

Đặt luật trong `PostUp`/`PostDown` của `wg-quick`, không dùng `iptables-persistent`: rule sinh ra và mất đi cùng `wg0`.

## Phòng tránh / bài học
- Kiểm thử từ đúng node chạy service, không chỉ từ control.
- SNAT gộp nhiều máy về một IP. Nếu đầu bên kia bật `tcp_tw_recycle` thì sẽ rớt SYN im lặng (xem bài `os/tcp-tw-recycle-nat-syn-bi-vut.md`).
- Đã `wg-quick up` bằng tay thì systemd vẫn `inactive` và `systemctl restart` sẽ fail. Bàn giao lại:
```bash
wg-quick down wg0; ip link del wg0 2>/dev/null
systemctl reset-failed wg-quick@wg0 && systemctl start wg-quick@wg0
```
