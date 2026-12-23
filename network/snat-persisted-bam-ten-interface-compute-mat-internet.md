# Đổi VLAN/DC xong compute mất Internet im lặng ⇒ rule SNAT persisted còn trỏ tên interface cũ

> **Môi trường:** Ubuntu 24.04 · `iptables-persistent` · compute không có IP public, đi ra qua NAT ở control01 · Ceph · **Mức độ:** cao · **Gặp lần đầu:** 09/2026

## Triệu chứng
- Compute không ra được Internet (không pull được image, không sync được NTP). Control vẫn bình thường.
- Kéo theo: chrony không sync, Ceph báo `HEALTH_WARN MON_CLOCK_SKEW`.
- Không có lỗi, không có log.

## Nguyên nhân gốc
`netfilter-persistent save` lưu rule kèm **tên** interface. Khi interface WAN đổi tên (đổi VLAN, đổi DC), rule vẫn được khôi phục lúc boot nhưng không khớp gói nào.

```
-A POSTROUTING -s 10.0.0.0/24 ! -d 10.0.0.0/24 -o bond1.340 -j MASQUERADE
                                                  ^^^^^^^^^ interface không còn tồn tại
pkts 0 bytes 0
```

## Cách kiểm tra
Bộ đếm `pkts` phải tăng khi compute có traffic ra ngoài.

```bash
iptables -t nat -L POSTROUTING -n -v | grep MASQUERADE
```

## Cách sửa
```bash
OLD=bond1.340; NEW=bond1.77
iptables -t nat -D POSTROUTING -s 10.0.0.0/24 ! -d 10.0.0.0/24 -o $OLD -j MASQUERADE 2>/dev/null
iptables -t nat -C POSTROUTING -s 10.0.0.0/24 ! -d 10.0.0.0/24 -o $NEW -j MASQUERADE 2>/dev/null \
  || iptables -t nat -A POSTROUTING -s 10.0.0.0/24 ! -d 10.0.0.0/24 -o $NEW -j MASQUERADE
netfilter-persistent save
```

Kiểm tra từ compute:
```bash
ping -c2 8.8.8.8 && curl -sI https://quay.io >/dev/null && echo OK
```

## Phòng tránh / bài học
- Thêm bước soát SNAT vào **mọi** checklist đổi VLAN/DC. Lỗi này không tự lộ ra, chỉ thấy khi compute cần pull image hoặc sync NTP.
- Nếu rule chỉ cần sống cùng một interface ảo (ví dụ `wg0`), đặt nó trong `PostUp`/`PostDown` thay vì persist.
