# `ceph orch osd rm --replace` ⇒ DB của OSD mới nằm trên HDD dù spec đúng

> **Môi trường:** Ceph Squid 19.2 (cephadm) · HDD OSD, DB/WAL trên SSD dùng chung · **Mức độ:** cao · **Gặp lần đầu:** 2026

## Triệu chứng

- OSD vừa thay có `bluefs_db_rotational=1`.
- LV data mất 280 GB (DB ăn chung HDD).
- Hiệu năng kém hẳn, cache hit rate khoảng 30 %.

## Nguyên nhân gốc

`--replace` xoá OSD, zap đĩa, rồi tạo lại bằng `ceph-volume`. Nếu SSD **đã có VG Ceph** (OSD khác đang dùng chung), `ceph-volume` không thêm LV vào VG đó mà tạo mọi thứ ngay trên HDD. `db_devices` và `db_slots` trong spec bị bỏ qua.

Bẫy liên quan: `db_slots` cũng không đáng tin khi batch đầu tiên có ít HDD hơn số slot. Ví dụ chỉ có 2 HDD thì SSD bị chia 2 LV, HDD thêm sau hết chỗ.

## Cách kiểm tra

```bash
ceph osd metadata <id> | grep -E "bluefs_db_rotational|bluefs_db_size|bluefs_db_devices"
vgs -o vg_name,vg_size,vg_free | grep ceph
ceph orch apply -i osd-spec.yaml --dry-run
```

## Cách sửa

**Phòng từ đầu:** đặt spec `unmanaged: true`, dùng `block_db_size` (kích thước chính xác) thay cho `db_slots`, và tạo OSD thay thế bằng tay:

```bash
lvcreate -L 280G -n osd-db-<ten> <ssd-vg>
docker run --rm --privileged \
  -v /run/ceph:/run/ceph -v /etc/ceph:/etc/ceph -v /dev:/dev \
  -v /run/udev:/run/udev -v /run/lvm:/run/lvm -v /run/lock/lvm:/run/lock/lvm -v /sys:/sys \
  --entrypoint ceph-volume <ceph-image> \
  lvm create --bluestore --data /dev/sdX --block.db /dev/<ssd-vg>/osd-db-<ten> --no-systemd
ceph orch ps --refresh
```

**Đã lỡ tạo sai:** chuyển DB sang SSD, không phải backfill lại:

1. Tạo LV DB trên SSD VG.
2. `ceph orch daemon stop osd.<N>` (dùng orch, không `docker stop`).
3. `ceph-volume lvm migrate` để chuyển DB sang LV mới (xem [thay SSD block.db](thay-ssd-block-db-khong-backfill.md) cho chi tiết lệnh và các bẫy).
4. `lvremove` LV DB cũ trên HDD.
5. `lvextend` LV data để lấy lại chỗ.
6. `ceph orch daemon start osd.<N>`.

## Phòng tránh / bài học

- Sau mỗi lần tạo OSD, kiểm `bluefs_db_rotational` phải bằng 0.
- Trước khi zap đĩa: `ceph osd out` và đợi `active+clean`.
