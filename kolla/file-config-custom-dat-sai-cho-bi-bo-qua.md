# File trong `/etc/kolla/config` nhìn như có hiệu lực nhưng không bao giờ được đọc ⇒ sai đường dẫn hoặc sai đuôi

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · **Mức độ:** trung bình · **Gặp lần đầu:** 09/2026

## Triệu chứng
Đã đặt override mà container vẫn chạy giá trị cũ. Ví dụ file ghi `heartbeat_in_pthread = True`, container chạy `false`.

## Nguyên nhân gốc
Kolla chỉ đọc **đúng** các đường dẫn khai trong `config.yml` của từng role. Lệch một bậc thư mục hay sai đuôi là bỏ qua **im lặng**.

| File dưới `/etc/kolla/config/` | Vì sao chết |
|---|---|
| `neutron/neutron.conf` | chỉ merge `neutron.conf` top-level + `neutron/<hostname>/neutron.conf` |
| `cinder/cinder.conf` | chỉ merge `cinder.conf` top-level + `cinder/<service>.conf` |
| `prometheus/alertmanager.yml` | kolla tìm `prometheus-alertmanager.yml` |
| `prometheus/<ten>.yml` chứa alert rule | rule được nhặt bằng `find pattern: "*.rules"` (không đệ quy) |
| `prometheus/alerts/<ten>.yml` | nằm trong thư mục con, lại đuôi `.yml` |
| `haproxy/<ten>.cfg` | chỉ merge `haproxy/services.d/*.cfg` |

Kolla-ansible chỉ đọc `node_custom_config` **từ deploy node**. Sửa bản trên control khác không có tác dụng.

## Cách kiểm tra
```bash
grep -rn "node_custom_config" /opt/kolla-ansible/share/kolla-ansible/ansible/roles/<role>/tasks/config.yml
docker exec <container> grep -rn <option> /etc/<service>/
```

## Cách sửa
Chuyển file về đúng đường dẫn/tên, `reconfigure --tags <service>`, rồi kiểm giá trị **trong container**. File chết thì dời ra khỏi `config/` để không đánh lừa người sau.

## Phòng tránh / bài học
- Option của service API (ví dụ `default_volume_type` của cinder-api) phải ở file top-level, không nhét vào `<service>/<container>.conf`.
- Tên file trong repo phải đúng tên trên production, nếu không rsync xong thành file chết.
