# Bật `count_usage_from_placement` ⇒ VM chờ confirm resize ăn quota gấp đôi

> **Môi trường:** Nova 2025.1 · một cell · **Mức độ:** trung bình · **Phát hiện:** 07/2026 (khảo sát, đọc code; chúng tôi không bật)

## Triệu chứng (khác biệt hành vi)

| Trạng thái VM | Mặc định | `count_usage_from_placement = true` |
|---|---|---|
| `VERIFY_RESIZE` | tính 1 lần | **tính gấp đôi** (allocation ở cả nguồn và đích) |
| `ERROR` chưa từng schedule | có tính | không tính |
| `SHELVED_OFFLOADED` | có tính | không tính, **unshelve có thể bị từ chối** |

## Nguyên nhân gốc

Cores/RAM được đếm từ allocation của Placement. `resize_confirm_window = 0` (mặc định) nghĩa là resize không tự confirm, VM kẹt `VERIFY_RESIZE` ăn gấp đôi vô thời hạn.

## Khi nào đáng bật

Option sinh ra cho cụm **nhiều cell**: cách đếm mặc định bỏ qua cell đang down (usage tính = 0, quota nới âm thầm). Cụm một cell gần như không được gì, cũng không nhanh hơn (2 query DB thành 1 query + 1 HTTP call).

## Nếu bật

```bash
# cả hai phải = 0
select count(*) from nova_api.instance_mappings where queued_for_delete is null;
select count(*) from nova_api.instance_mappings where user_id is null;
# khác 0: docker exec nova_api nova-manage db online_data_migrations
```

- Đặt kèm `resize_confirm_window` (ví dụ `300`).
- Nhiều nova chung một placement thì không bật.

## Tham khảo

- <https://docs.openstack.org/nova/2025.1/configuration/config.html>
