# Multi-attach không bật mà không báo lỗi ⇒ extra spec phải đúng chuỗi `<is> True`

> **Môi trường:** OpenStack 2025.1 · Cinder RBD · **Mức độ:** trung bình · **Gặp lần đầu:** 2026

## Triệu chứng

Tạo type và volume thành công, nhưng `multiattach=False`. Chỉ lộ khi attach vào VM thứ hai.

## Nguyên nhân gốc

RBD driver so sánh chuỗi tuyệt đối `"<is> True"`. Ghi `True`, `<is> true`, hay thiếu khoảng trắng đều bị coi là không bật.

## Cách sửa

```bash
openstack volume type set --property multiattach='<is> True' \
  --property volume_backend_name=<backend> <type>
openstack volume create --type <type> --size 10 test-shared
openstack volume show test-shared -c multiattach      # phải True
```

## Phòng tránh / bài học — biết trước khi mở cho người dùng

- OpenStack **không** đồng bộ ghi. Mount `rw` ext4/xfs trên 2 VM là hỏng dữ liệu. Cần cluster filesystem hoặc 1 ghi + N đọc; muốn chia sẻ file thì dùng Manila.
- Cinder tắt `exclusive-lock, object-map, fast-diff, journaling` trên image multiattach: `rbd du` chậm, backup incremental mất fast-diff. Đừng đặt làm type mặc định.
- Không hỗ trợ: attach vào VM `SHELVED_OFFLOADED`, swap volume khi có hơn 1 attachment, retype/extend khi `in-use`, kết hợp encryption.
