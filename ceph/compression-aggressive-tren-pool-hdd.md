# Compression `aggressive` trên pool HDD ⇒ blob 8K, 90 % bị từ chối, metadata phình

> **Môi trường:** Ceph Squid 19.2 · RBD cho VM · **Mức độ:** trung bình · **Gặp lần đầu:** 10/2026

## Triệu chứng

Đo 60 s trên 3 HDD OSD: **88–90 % lần nén bị từ chối**, blob trung bình 8 KB. Cùng lúc đó SSD OSD chỉ 3–5 % từ chối, blob 50 KB.

## Nguyên nhân gốc

RBD không gửi hint sequential, nên trên HDD BlueStore dùng `compression_min_blob_size_hdd` (**8192**) làm cỡ blob. Blob 8K chỉ được giữ dạng nén khi xuống ≤ 4K, nên phần lớn bị từ chối.

Hệ quả trên HDD:

- Object 4 MB thành 512 blob thay vì 64, metadata phình.
- Tốn CPU nén vô ích.
- Ghi đè nhỏ lên blob nén không sửa tại chỗ được, sinh GC và phân mảnh.

Đổi lại chỉ tiết kiệm khoảng 14 % pool HDD. Pool SSD thì nén đáng giá (8,6 → 2,0 TiB).

## Cách kiểm tra

```bash
ceph config get osd bluestore_compression_mode
ceph tell osd.N perf dump | grep -E "compress_(success|rejected)|bluestore_blob"
```

## Cách sửa

Tắt ở mức pool, giữ global cho SSD (pool-level thắng global):

```bash
ceph osd pool set <pool-hdd> compression_mode none
ceph osd pool get <pool-hdd> compression_mode
```

Kết quả đo ngay sau: blob trung bình HDD từ 8 lên 58–60 KB. Dữ liệu cũ đã nén vẫn đọc bình thường, không cần rewrite.

Rollback: đặt lại `compression_mode aggressive` trên pool.

## Phòng tránh / bài học

- Tăng `compression_min_blob_size` lên 64K không phải lựa chọn tốt: ghi đè nhỏ lên blob nén 64K trên HDD còn phân mảnh hơn.
- Tắt nén **không** đổi đường ghi xuống HDD (ghi nhỏ vẫn đi deferred). "Blob 64K" là cách chia extent, không phải cỡ I/O.
