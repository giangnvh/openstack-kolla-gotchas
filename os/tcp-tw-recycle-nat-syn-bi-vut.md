# Ping 0% mất gói nhưng TCP timeout 30–40% ⇒ `tcp_tw_recycle=1` sau NAT

> **Môi trường:** CentOS 7 (kernel 3.10) chạy cụm Ceph backup · client đi qua NAT/WireGuard · **Mức độ:** cao · **Gặp lần đầu:** 09/2026

## Triệu chứng
- `ping` không mất gói, TCP tới host chập chờn: **timeout** chứ không `Connection refused`, không log ở đâu cả.
- Đổi theo thời gian nên dễ đổ cho "mạng chập chờn" hoặc "service lỗi".

## Nguyên nhân gốc
`net.ipv4.tcp_tw_recycle = 1` bật **timestamp cache theo IP nguồn**: SYN mang TCP timestamp nhỏ hơn giá trị gần nhất đã thấy từ IP đó bị **drop im lặng** (đếm vào `TcpExtPAWSPassive`).

Vỡ với mọi client sau NAT, vì nhiều máy chung IP nguồn nhưng đồng hồ timestamp độc lập theo uptime. Ở đây hub SNAT gộp 9 máy vào một IP; máy vừa reboot (uptime ~8 ngày) luôn thua máy hub (186 ngày).

Tuỳ chọn này đã bị xoá khỏi kernel Linux 4.12+.

## Cách kiểm tra
```bash
sysctl net.ipv4.tcp_tw_recycle        # =1 là dính
nstat -az | grep PAWSPassive          # tăng đều = đang vứt SYN
```

Đừng nhầm với tràn accept queue: `ListenOverflows`/`ListenDrops` là counter tích luỹ từ boot, phải đo **delta**. Trường hợp này delta = 0, `Recv-Q` mọi listener = 0.

Phép thử phân định tốt nhất: gọi **cùng service, cùng máy** qua một đường **không bị NAT** (ví dụ cluster network). Kết quả 10/10, trong khi đường bị NAT chỉ khoảng 30%. ICMP không mang TCP timestamp nên `ping` che mất vấn đề.

## Cách sửa
Sửa trên mọi node đích:

```bash
cp -a /etc/sysctl.conf /etc/sysctl.conf.bak-twrecycle-$(date +%Y%m%d-%H%M%S)
sed -i 's|^net\.ipv4\.tcp_tw_recycle *= *1|net.ipv4.tcp_tw_recycle = 0|' /etc/sysctl.conf
sysctl -w net.ipv4.tcp_tw_recycle=0
```
Rollback: chép lại file `.bak`.

Kết quả đo: 2/25 → **25/25** kết nối thành công, `PAWSPassive` ngừng tăng.

## Phòng tránh / bài học
- Trên CentOS 7, `/etc/sysctl.d/99-sysctl.conf` là **symlink tới `/etc/sysctl.conf`**, chạy sau mọi file `99-a…`–`99-r…`. Thêm `99-no-tw-recycle.conf` sẽ bị ghi đè khi reboot trong khi runtime vẫn đúng. Sửa thẳng `/etc/sysctl.conf`.
- Đừng chạy `sysctl --system` để áp: nó xoá mọi giá trị đã set runtime mà chưa persist.
- Giữ `tcp_tw_reuse=1` (chỉ chiều đi ra).
- TIME_WAIT sẽ tăng (đo ~9.000 → ~11.500), bình thường với `tcp_max_tw_buckets` lớn.
