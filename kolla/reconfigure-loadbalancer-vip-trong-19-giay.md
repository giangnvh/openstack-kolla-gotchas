# `reconfigure --tags loadbalancer` làm VIP trống ~19 s ⇒ handler không đợi backup sẵn sàng

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · HAProxy/Keepalived/ProxySQL · **Mức độ:** cao · **Gặp lần đầu:** 11/2026

## Triệu chứng
Thêm một frontend vào `services.d/` rồi reconfigure: API/DB qua VIP mất khoảng 19 s, VIP nhảy sang node không ngờ và ở lại đó.

| Mốc | Sự kiện |
|---|---|
| T+0 | dừng haproxy 2 node backup → 2 node FAULT |
| T+26 s | haproxy backup lên lại, còn đang đếm `rise` |
| T+29 s | handler dừng haproxy **master** → 3/3 node FAULT |
| T+29 → T+48 s | không node nào giữ VIP |
| T+48 s | một node lên MASTER (không theo priority), `nopreempt` giữ VIP ở đó |

## Nguyên nhân gốc
Handler làm "backup trước, master sau" nhưng không đợi `check_alive rise 10` (10 × 2 s = 18 s).

Kéo theo: node cũ còn **400 socket src = VIP** (uwsgi, nova-conductor → `VIP:3306`), treo 15 phút. Handler cũng restart proxysql ở node backup nếu config lệch.

## Cách sửa
Sau sự cố, cắt socket mồ côi ngay trên node mất VIP:
```bash
ss -K state established src 10.0.0.10
ss -K state established src 203.0.113.10
```

Lần sau đổi HAProxy thì không dùng handler:
```bash
kolla-ansible genconfig -i /etc/kolla/multinode -t loadbalancer
# docker restart haproxy trên 2 node BACKUP
# đợi "Entering BACKUP STATE" trong docker logs keepalived của cả hai (>= 18 s)
# docker restart haproxy trên node MASTER, rồi ss -K ... src <VIP> trên node đó
```
VIP vẫn dời một lần nhưng không có khoảng trống.

## Phòng tránh / bài học
Hướng reload không rớt kết nối (haproxy chạy `-W`: `kolla_set_configs` rồi `kill -USR2` master) **chưa được thử**. Thử trên một node backup trước khi tin.
