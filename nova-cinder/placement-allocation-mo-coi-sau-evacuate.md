# Node 0 VM mà Placement vẫn báo dùng 56 GiB ⇒ allocation mồ côi, `audit --delete` báo thành công nhưng không xoá

> **Môi trường:** OpenStack 2025.1 (Nova, Placement) · **Mức độ:** trung bình · **Gặp lần đầu:** 10/2026

## Triệu chứng

- Sau evacuate, node nguồn đã boot lại nhưng 11/34 VM vẫn giữ allocation trên resource provider của nó.
- `nova-manage placement audit --delete` in `Deleted allocations … Processed 11`, exit 4, **nhưng 11 allocation còn nguyên**.
- Live-migrate/resize VM ra khỏi một node quá tải vCPU bị 409.

## Nguyên nhân gốc

- Evacuate tạo allocation ở đích và giữ allocation ở nguồn cho tới khi nova-compute nguồn tự dọn. Ở ca này nó không dọn và không log cảnh báo.
- `--delete` thực chất `PUT /allocations/<consumer>`, ghi lại **toàn bộ** allocation của consumer. Placement kiểm capacity mọi RP trong payload. Một RP đích đang vượt capacity (142 vCPU trên 128) nên trả 409.
- Lệch `allocation_ratio`: vài node được đặt tay trong Placement (6.0), node khác giữ `initial_cpu_allocation_ratio` 4.0.

## Cách kiểm tra

```bash
docker exec nova_api nova-manage placement audit --verbose --resource_provider <rp-uuid>   # dry-run
curl -s -H "X-Auth-Token: $TOK" -H "OpenStack-API-Version: placement 1.39" \
  "http://10.0.0.10:8780/resource_providers/<rp-uuid>/allocations"
```

Không tin output của `--delete`; luôn GET lại.

## Cách sửa

1. Đưa `VCPU allocation_ratio` của RP đang vượt về cùng chuẩn (PUT inventories; bền nếu `cpu_allocation_ratio` để trống trong `nova.conf`).
2. Ghi lại từng consumer bằng `PUT /allocations/<consumer-uuid>`, microversion 1.38, kèm `consumer_type: "INSTANCE"` (consumer cũ có type `unknown`), payload chỉ còn RP của host thật, `consumer_generation` lấy từ GET.
3. GET lại để xác nhận.

## Phòng tránh / bài học

- Đặt `cpu_allocation_ratio` tường minh và đồng nhất, đừng chỉnh tay trong Placement.
- Sau mỗi đợt evacuate, chạy audit dry-run.
