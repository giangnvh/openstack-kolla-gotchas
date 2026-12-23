# Cấu hình trong `globals.yml` "đã bật" mà không có tác dụng ⇒ Kolla bỏ qua biến lạ không cảnh báo

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · **Mức độ:** trung bình · **Gặp lần đầu:** 09/2026

## Triệu chứng
Mount NFS chuẩn bị cho Prometheus nằm trống suốt 5 tháng, dù đã khai biến trong `globals.yml`.

## Nguyên nhân gốc
Biến không tồn tại trong kolla-ansible thì **không lỗi, không warning**. Nó đơn giản không làm gì.

Các biến no-op đã gặp:

| Biến | Thực tế |
|---|---|
| `prometheus_datadir_volume` | Role hardcode volume `prometheus_server` |
| `enable_chrony` | Role `chrony` đã bị gỡ khỏi kolla; NTP do host `chronyd` |
| `storage_interface` | Không dùng (vô hại khi Ceph là external) |
| `database_address_family` | Không dùng (ipv4 vốn là mặc định) |

## Cách kiểm tra
```bash
A=/opt/kolla-ansible/share/kolla-ansible/ansible
grep -oE '^[a-z_][a-z0-9_]*:' /etc/kolla/globals.yml | tr -d ':' | sort -u | while read v; do
  grep -rqE "\b${v}\b" "$A" 2>/dev/null || echo "NO-OP: $v"
done
```
Đối chứng để tin kết quả: `api_interface` ra 27 hit, `tunnel_interface` ra 4 hit.

## Cách sửa
Gỡ biến no-op, hoặc dùng đúng cơ chế mà kolla hỗ trợ. Kiểm cái mình mong đợi (volume, container) có thật sự đổi không.

## Phòng tránh / bài học
Chạy lại lệnh quét **sau mỗi lần upgrade kolla-ansible**. Biến hợp lệ hôm nay có thể bị gỡ ở release sau và âm thầm thành no-op.
