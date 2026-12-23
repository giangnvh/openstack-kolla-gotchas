# Đặt `repeat_interval` thật lớn để "báo một lần" mà vẫn bị nhắc lại ⇒ vượt data retention 120h

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · Alertmanager · **Mức độ:** thấp · **Gặp lần đầu:** 10/2026

## Triệu chứng
3 warning treo nhiều ngày bị nhắc khoảng 18 tin/ngày (`repeat_interval: 4h`), không phải flapping. Đặt interval rất lớn (`8760h`) cũng vẫn gửi lại.

## Nguyên nhân gốc
Alertmanager chỉ nhớ đã gửi gì trong `--data.retention` (mặc định **120h**). Hết hạn thì coi như chưa gửi. Role kolla 2025.1 hardcode lệnh chạy trong `prometheus-alertmanager.json.j2`, không có biến để đổi retention.

## Cách kiểm tra
```bash
changes(ALERTS{component="ceph"}[24h])     # 0 = không phải flapping
```

## Cách sửa
Đặt `repeat_interval: 119h` cho route warning. Muốn đúng "một lần" phải patch template thêm `--data.retention` (thêm một patch phải soát mỗi lần upgrade).

**Secret trong file custom: dùng biến Jinja.** Kolla render file trong `/etc/kolla/config` bằng Jinja và nạp `passwords.yml` làm extra vars. Trong git ghi biến, không ghi placeholder (kiểu `REPLACE_ME` mà chép nguyên lên production là mất kênh alert):

| File | Biến | Nguồn |
|---|---|---|
| `prometheus/prometheus-alertmanager.yml` | `{{ alertmanager_notify_url }}` | key tự thêm vào `passwords.yml` |
| `keepalived/keepalived.conf` | `{{ keepalived_password }}` | kolla sinh |
| `cinder/cinder-volume.conf` | `{{ cinder_rbd_secret_uuid }}` | kolla sinh |

Template `{{ }}` của chính Alertmanager phải bọc `{% raw %}`.

## Phòng tránh / bài học
- Đừng silence một alert chung kiểu "Ceph WARN kéo dài": nguyên nhân WARN mới cũng câm theo.
- Đổi sang biến mà giá trị render y hệt thì `reconfigure --check` báo không đổi; kiểm như vậy trước khi áp. Đừng reconfigure loadbalancer chỉ vì đổi comment (VIP sẽ nhảy).
- Sau upgrade (`kolla-mergepwd`) kiểm key tự thêm còn trong `passwords.yml`.
