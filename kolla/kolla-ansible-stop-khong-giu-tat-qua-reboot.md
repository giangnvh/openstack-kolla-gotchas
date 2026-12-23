# `kolla-ansible stop` rồi reboot, container chạy lại hết ⇒ systemd unit vẫn `enabled`

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · **Mức độ:** trung bình · **Gặp lần đầu:** 09/2026

## Triệu chứng
Shutdown có kiểm soát để di dời; 4 ngày sau bật máy, **53/55 container tự chạy lại** trên control01, gồm `keepalived` (crash-loop vì config trỏ interface cũ) và `masakari_hostmonitor` (thử fence compute khi BMC chưa thông).

## Nguyên nhân gốc
Kolla 2025.1 tạo một unit `kolla-<name>-container.service` cho mỗi container, ở trạng thái `enabled`. `kolla-ansible stop` dừng container nhưng không disable unit. Không phải do `docker_restart_policy`.

## Cách kiểm tra
```bash
systemctl list-units --type=service --state=running | grep kolla-
systemctl list-unit-files 'kolla-*'
```

## Cách sửa
```bash
systemctl disable --now kolla-<name>-container
```

## Phòng tránh / bài học
- Shutdown trước di dời/bảo trì dài: disable unit, đặc biệt keepalived, haproxy, masakari.
- `deploy`/`reconfigure` sẽ **enable lại**. Kiểm sau mỗi lần chạy nếu đang cố ý giữ service tắt.
