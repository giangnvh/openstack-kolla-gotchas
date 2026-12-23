# Bật write cache HDD khi OSD đang chạy ⇒ FLUSH bị device-mapper nuốt, mất điện là hỏng OSD

> **Môi trường:** Ceph Squid 19.2 (cephadm) · HDD SAS OSD trên LVM · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng

Không có log, không có alert. Dấu hiệu duy nhất: `iostat -x` cột **`f/s` = 0** ở ổ đó, trong khi ổ write-back khác có 10–15/s.

```
dm-5  disk=sdg  dm.wc="write through"  disk.wc="write back"
```

## Nguyên nhân gốc

OSD ghi qua LV (`/dev/dm-N`), không ghi thẳng `/dev/sdX`. Device-mapper **chỉ đọc cờ write-cache của ổ lúc nạp bảng** (boot hoặc activate LV), sau đó không cập nhật nữa.

Bật write cache lúc OSD đang chạy thì kernel hoàn tất FLUSH ngay ở tầng dm. Ổ không bao giờ nhận FLUSH. `fdatasync` của BlueStore báo thành công trong khi dữ liệu còn nằm trong cache mất điện là mất.

## Cách kiểm tra

```bash
cat /sys/block/sdX/queue/write_cache
cat /sys/block/dm-N/queue/write_cache      # phải giống ổ bên dưới
iostat -dxy sdX 10 2                        # nhìn cột f/s
```

## Cách sửa

Không dùng `sdparm` hoặc `smartctl -s wcache`: chúng đổi ở ổ nhưng kernel không biết. Ghi qua sysfs `cache_type` (không thêm tiền tố `temporary`) thì kernel gửi MODE SELECT lưu vào ổ và tự cập nhật cờ của mình.

```bash
smartctl -i /dev/sdX | grep Serial                       # đối chiếu serial, tên sdX đổi sau reboot
echo "write back" > /sys/class/scsi_disk/<H:C:T:L>/cache_type

# Nạp lại bảng dm — bước bắt buộc
MN=$(dmsetup info -c --noheadings -o name /dev/dm-N)
dmsetup reload $MN --table "$(dmsetup table $MN)" && dmsetup resume $MN   # I/O dừng vài ms
cat /sys/block/dm-N/queue/write_cache
iostat -dxy sdX 10 2                                      # f/s > 0
```

- `lvchange --refresh` là **no-op** (libdm thấy bảng y hệt nên không reload).
- Restart OSD **không đủ**. Chỉ `dmsetup reload`, deactivate/activate LV (phải stop OSD), hoặc reboot.
- Hoàn tác: ghi `write through` vào `cache_type` rồi lặp lại `dmsetup reload` + `resume`.
- HDD mới: đặt `cache_type` **trước** khi `lvcreate`.

## Phòng tránh / bài học

- Ổ cũ mang theo trạng thái cache từ đời trước (từng nằm sau RAID controller thường bị tắt cache). Cùng một lô có thể lẫn write through và write back. Trạng thái đi theo ổ, không theo slot hay model.
- **Write back chưa chắc nhanh hơn.** Chúng tôi thử trên một OSD: tầng đĩa nhanh hơn (13 so với 18 ms mỗi ghi) nhưng p95 commit của OSD **gấp khoảng 2 lần** (32–78 ms so với 15–36 ms). Lý do: mỗi commit `fdatasync` sinh FLUSH, ổ write-back phải đổ cache ngay trên đường commit. Cụm chúng tôi chuẩn hoá **write through**. Hãy đo trên cụm của bạn.
