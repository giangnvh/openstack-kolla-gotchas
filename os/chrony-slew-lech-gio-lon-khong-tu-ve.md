# Ceph `MON_CLOCK_SKEW` kéo dài dù mạng đã thông ⇒ chrony đang slew, phải `makestep`

> **Môi trường:** Ubuntu 24.04 · chrony · Ceph · **Mức độ:** trung bình · **Gặp lần đầu:** 09/2026

## Triệu chứng
Sau khi chuyển DC, mon lệch 1,53 s / 1,97 s / 1,53 s, `HEALTH_WARN MON_CLOCK_SKEW` không tự hết.

## Nguyên nhân gốc
Node boot khi chưa có Internet thì chrony không bắt được nguồn nào (`Reference ID: 00000000`). Khi mạng thông lại, chrony chỉnh **trượt chậm** (slew) chứ không step, nên lệch 1–2 giây mất rất lâu mới về. Ceph chỉ chịu 0,05 s.

## Cách kiểm tra
```bash
chronyc tracking
ceph time-sync-status
```
Đừng đo bằng cách so `date` qua nhiều lần `ssh` tuần tự: mỗi lần ssh mất khoảng 0,7 s, bạn đang đo độ trễ SSH (từng suýt báo sai "lệch 5,3 giây").

## Cách sửa
```bash
chronyc -a burst 4/4 && sleep 10 && chronyc -a makestep
```

## Phòng tránh / bài học
- Sau sự cố mạng hoặc chuyển DC, kiểm NTP chủ động.
- Kolla đã bỏ role `chrony`: `enable_chrony` trong `globals.yml` không làm gì. NTP do `chronyd` của host, cần tự giám sát.
