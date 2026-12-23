# Member không tạo được port với `fixed_ips` ⇒ policy mặc định của Epoxy chỉ cho admin

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · Neutron · **Mức độ:** thấp · **Gặp lần đầu:** 2026

## Triệu chứng
User role `member` bị từ chối khi tạo port có chỉ định `fixed_ips`.

## Nguyên nhân gốc
Policy mặc định của Neutron ở Epoxy để thao tác này cho admin.

## Cách sửa
Thêm vào `/etc/kolla/config/neutron/policy.yaml`:

```yaml
"create_port:fixed_ips": "role:admin or role:member"
"create_port:fixed_ips:ip_address": "role:admin or role:member"
"create_port:fixed_ips:subnet_id": "role:admin or role:member"
```
```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags neutron
```
Rollback: bỏ 3 dòng rồi reconfigure lại.

## Phòng tránh / bài học
Đây là nới quyền. Chỉ làm khi bạn thật sự muốn member tự chọn IP.
