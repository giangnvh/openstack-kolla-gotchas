# Sau khi bật unified limits, `openstack quota set` cho Nova trả 200 mà không ghi gì

> **Môi trường:** Nova 2025.1 · Cinder 26.2 · Neutron 2025.1 · **Mức độ:** cao · **Phát hiện:** 07/2026 (đọc code)

## Triệu chứng

Script, Horizon hoặc hệ thống quản trị set `--instances/--cores/--ram` chạy không lỗi nhưng giá trị không đổi.

## Nguyên nhân gốc

`nova/api/openstack/compute/quota_sets.py`: khi `use_unified_limits()` đúng, `PUT /os-quota-sets` bỏ hết giá trị nhận vào rồi trả 200.

Phần Cinder/Neutron trong cùng lệnh vẫn ghi bình thường, nên rất dễ tưởng lệnh chạy đúng. Cinder và Neutron bản này chưa hỗ trợ unified limits; registered limit `volumes`, `network`, `port`… trong Keystone không service nào đọc.

## Cách sửa

Chuyển phần Nova sang Keystone:

```bash
openstack limit create --project <project-id> --service nova --region RegionOne \
  --resource-limit 50 servers
openstack limit set --resource-limit 80 <limit-id>
openstack limit list --project <project-id>
```

`-1` là không giới hạn; `0` là chặn hoàn toàn.

## Phòng tránh / bài học

- Trước khi bật, liệt kê mọi công cụ đang gọi `os-quota-sets`.
- Sau khi set quota, đọc lại để xác nhận.

## Tham khảo

- <https://docs.openstack.org/nova/2025.1/admin/unified-limits.html>
