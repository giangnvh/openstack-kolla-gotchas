# SSD chứa block.db sắp hỏng ⇒ chuyển DB đi bằng `ceph-volume lvm migrate`, không cần dựng lại OSD

> **Môi trường:** Ceph BlueStore. Đã chạy thật trên **Octopus 15.2.17 (cephadm, CentOS 7)**; `migrate`/`new-db` có từ đó trở lên · **Mức độ:** cao · **Gặp lần đầu:** 11/2026

## Triệu chứng

Một SSD làm DB/WAL cho nhiều HDD OSD báo lỗi uncorrectable trong SMART. Một OSD bị suicide timeout, khởi động lại thì RocksDB báo corruption.

## Nguyên nhân gốc

SSD DB hỏng kéo theo mọi OSD dùng nó. Cách thường làm (xoá hết rồi tạo lại) tốn nhiều ngày backfill. Nhưng OSD nào còn **đọc được DB** thì chỉ cần chép DB đi chỗ khác.

Không áp dụng khi DB đã hỏng hoặc SSD đã chết hẳn. Khi đó phải `out` và tạo lại OSD.

## Cách kiểm tra

```bash
# OSD nào thật sự dùng SSD hỏng: tin symlink, đừng tin tag LVM
for d in /var/lib/ceph/<fsid>/osd.*; do
  echo "${d##*.} db=$(readlink $d/block.db) wal=$(readlink $d/block.wal)"
done
smartctl -l error /dev/sdX                 # LBA lỗi, đối chiếu với vùng từng partition
ceph osd ok-to-stop <id>
```

## Cách sửa

Ba pha, mỗi lần một OSD: (1) chuyển DB về HDD chính, (2) thay SSD, (3) đưa DB sang SSD mới. Mỗi OSD chỉ tắt trong lúc chép RocksDB.

Trước hết: đặt mọi OSD spec thành `unmanaged: true`, nếu không cephadm sẽ biến SSD mới thành OSD.

**Pha 1 — DB về HDD**

```bash
ceph osd add-noout osd.$ID
ceph orch daemon stop osd.$ID
# chờ tắt THẬT: unit inactive VÀ hết tiến trình
until [ "$(systemctl is-active ceph-$FSID@osd.$ID)" != active ] \
      && ! pgrep -f "ceph-osd .*-n osd\.$ID( |$)" >/dev/null; do sleep 2; done
systemctl is-active ceph-$FSID@osd.$ID      # phải là inactive

cephadm shell --name osd.$ID -- ceph-volume lvm migrate \
  --osd-id $ID --osd-fsid $OSD_FSID --from db wal --target <vg>/<data-lv> --no-systemd

# DB là PARTITION: gỡ tag tay (bẫy 1)
lvs --noheadings -o lv_tags /dev/<vg>/<data-lv> | tr ',' '\n' | tr -d ' ' \
  | grep -E '^ceph\.(db|wal)_(uuid|device)=' \
  | while read t; do lvchange --deltag "$t" /dev/<vg>/<data-lv>; done

cephadm shell --name osd.$ID -- ceph-bluestore-tool fsck --path /var/lib/ceph/osd/ceph-$ID
ceph orch daemon start osd.$ID
ceph osd rm-noout osd.$ID
```

**Pha 2** — thay SSD (chọn đúng ổ theo serial), `pvcreate`, `vgcreate`, tạo một LV DB cho mỗi OSD. Chừa khoảng 10 % VG trống. SSD thay thế nên là loại enterprise có PLP.

**Pha 3 — DB sang SSD mới.** Phải làm 2 bước; một lệnh `migrate` thẳng vào LV mới bị từ chối.

```bash
cephadm shell --name osd.$ID -- ceph-volume lvm new-db \
  --osd-id $ID --osd-fsid $OSD_FSID --target <vg-moi>/db-osd.$ID --no-systemd
cephadm shell --name osd.$ID -- ceph-volume lvm migrate \
  --osd-id $ID --osd-fsid $OSD_FSID --from data --target <vg-moi>/db-osd.$ID --no-systemd
```

Kiểm sau cùng: `bluefs_dedicated_db "1"`, `bluefs_db_rotational "0"`, `slow_used_bytes` ≈ 0. `slow_total_bytes` còn khác 0 là bình thường trên Octopus.

### Số đo

| Việc | Thời gian |
|---|---|
| Pha 1, DB 19–27 GB | chép 164–232 s, fsck 5–8 phút, OSD tắt 9–14 phút |
| Pha 3, DB 10–26 GB | chép 145–331 s, fsck 3–7,5 phút, OSD tắt 6–14 phút |

Không PG nào inactive, không backfill.

### Sự cố và rollback

| Triệu chứng | Xử lý |
|---|---|
| Pha 1 lỗi I/O | OSD vẫn ở trạng thái cũ, start lại được. Thử lại một lần, vẫn lỗi thì dựng lại OSD đó |
| OSD không start, `unable to find a device with uuid` | Quên gỡ tag |
| fsck báo duy nhất lỗi `bluefs_extents inconsistency` | `ceph-bluestore-tool repair --path …`. Có lỗi khác thì dừng |
| `BLUEFS_SPILLOVER` | `lvextend` LV DB, `bluefs-bdev-expand`, rồi migrate `--from data` lại |

## Phòng tránh / bài học — các bẫy

1. **DB trên partition:** `ceph-volume` không gỡ tag `ceph.db_uuid` khỏi LV data. Mỗi lần OSD start, `lvm activate` đọc tag và gắn lại partition cũ, chứa DB lỗi thời. (DB là LV thì tag được gỡ tự động.)
2. Tag `ceph.db_device` trong `ceph-volume lvm list` là đường dẫn lúc tạo OSD, có thể sai.
3. `ceph orch daemon stop` trả về ngay. Kiểm `is-active` quá sớm thì tiến trình OSD vẫn đang chạy; migrate lúc đó là hai tiến trình cùng ghi một BlueFS.
4. SSD trống + OSD spec còn managed = thêm một OSD ngoài ý muốn.
5. Đừng "restart thử" OSD có DB trên SSD lỗi: replay WAL dễ đụng đúng vùng hỏng.
