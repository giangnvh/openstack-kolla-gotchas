# Kéo deep-scrub interval nhưng đặt ở scope `osd` ⇒ `PG_NOT_DEEP_SCRUBBED` không bao giờ hết

> **Môi trường:** Ceph Squid 19.2 · HCI · **Mức độ:** thấp · **Gặp lần đầu:** 2026

## Triệu chứng

Đã kéo deep-scrub interval lên 14 ngày, scrub vẫn chạy khoẻ, nhưng `PG_NOT_DEEP_SCRUBBED` cứ nổ.

## Nguyên nhân gốc

Cảnh báo do **mgr** phát, ở mốc `interval × (1 + mon_warn_pg_not_deep_scrubbed_ratio)` (ratio 0.75). Đặt ở scope `osd` thì mgr/mon vẫn dùng default 7 ngày, nên cảnh báo ở 12,25 ngày trong khi OSD mãi 14 ngày mới scrub.

Trên HCI còn một nguyên nhân nữa: `osd_scrub_load_threshold` default 0.5 quá thấp. Loadavg của compute luôn cao hơn, Ceph bỏ qua scrub.

## Cách kiểm tra

```bash
ceph config dump | grep -E "scrub"
ceph health detail | grep -i scrub
```

## Cách sửa

```bash
ceph config set global osd_deep_scrub_interval 1209600   # 14 ngày
ceph config set osd osd_scrub_load_threshold 4.0
```

Với scope `global`, cảnh báo dời sang 24,5 ngày; PG quá 14 ngày được scrub bắt buộc (bỏ qua cửa sổ giờ và load).

## Phòng tránh / bài học

- Tham số mà mgr/mon cũng đọc thì đặt ở `global`.
- `osd_scrub_begin_hour`/`end_hour` tính theo giờ trong container cephadm, tức **UTC**, không theo timezone của host.
