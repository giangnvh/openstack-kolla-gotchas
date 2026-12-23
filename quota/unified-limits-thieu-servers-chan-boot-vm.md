# Bật `UnifiedLimitsDriver` khi thiếu registered limit `servers` ⇒ chặn boot VM toàn cụm

> **Môi trường:** Nova 2025.1 · Keystone · Kolla-Ansible 21.x · **Mức độ:** cao · **Phát hiện:** 07/2026 (đọc code và dry-run; chúng tôi không bật)

## Triệu chứng

Mọi lệnh tạo VM bị từ chối "over quota".

## Nguyên nhân gốc

Default: `unified_limits_resource_strategy = require`, `unified_limits_resource_list = servers`. Resource **trong list** mà thiếu registered limit thì limit = **0**. Resource ngoài list mà thiếu thì coi là unlimited.

Bẫy kèm theo:

- Kolla-Ansible 2025.1 không sinh section `[oslo_limit]` trong `nova.conf`, phải tự khai.
- `[oslo_limit] endpoint_id` bắt buộc; rỗng là `ValueError`.
- User `nova` cần role `reader` trên system scope.
- Tên resource khác: `instances` → `servers`, `cores` → `class:VCPU`, `ram` → `class:MEMORY_MB`, `key_pairs` → `server_key_pairs`, `metadata_items` → `server_metadata_items`. Limit tạo bằng tên cũ thì Nova không đọc.
- `class:DISK_GB` không có quota cũ tương ứng, công cụ migrate không tạo.

## Cách làm đúng thứ tự

```bash
openstack role add --user nova --user-domain Default --system all reader
docker exec nova_api nova-manage limits migrate_to_unified_limits --dry-run --verbose
docker exec nova_api nova-manage limits migrate_to_unified_limits --verbose
openstack registered limit list --service nova        # thiếu `servers` thì DỪNG
# override theo project phải chạy riêng từng project với --project-id
```

Rồi mới thêm config và reconfigure:

```ini
[quota]
driver = nova.quota.UnifiedLimitsDriver

[oslo_limit]
endpoint_id = <nova-internal-endpoint-id>
auth_type = password
auth_url = {{ keystone_internal_url }}
username = {{ nova_keystone_user }}
user_domain_name = {{ default_user_domain_name }}
password = {{ nova_keystone_password }}
system_scope = all
cafile = {{ openstack_cacert }}
```

Ngay sau đó boot một VM thử. Lỗi quota thì rollback: bỏ dòng `driver` và `reconfigure --tags nova`. Dữ liệu quota cũ trong `nova_api.quotas` vẫn còn nguyên.

## Phòng tránh / bài học

- Tạo limit khi còn driver cũ là an toàn (driver cũ không đọc Keystone).
- Xem thêm [quota set thành no-op](unified-limits-quota-set-thanh-no-op.md).
- Glance có `use_keystone_limits` với bẫy tương tự khi thiếu `image_size_total` và các limit liên quan.

## Tham khảo

- <https://docs.openstack.org/nova/2025.1/admin/unified-limits.html>
- <https://docs.openstack.org/keystone/2025.1/admin/unified-limits.html>
