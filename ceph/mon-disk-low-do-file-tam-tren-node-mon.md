# `MON_DISK_LOW` dù mon store chỉ vài chục MB ⇒ file tạm trên `/` của node mon

> **Môi trường:** Ceph (cephadm) · HCI · **Mức độ:** trung bình · **Gặp lần đầu:** 05/2026

## Triệu chứng

`MON_DISK_LOW`, trong khi `du` mon store vẫn nhỏ.

## Nguyên nhân gốc

Cảnh báo tính theo **% trống của filesystem chứa mon store**, không phải kích thước mon store. Ca của chúng tôi: 103 GB file tạm khi build/convert image Windows nằm trong `/root` của một node mon. Mon đầy đĩa có thể mất quorum.

## Cách kiểm tra

```bash
ceph health detail
df -h /var/lib/ceph
du -xh --max-depth=2 / 2>/dev/null | sort -h | tail -20
```

## Cách sửa

Dời file tạm ra khỏi node mon.

Hạ `mon_data_avail_warn` chỉ là băng tạm. Hạ bằng mức `mon_data_avail_crit` (5) thì mất luôn cảnh báo sớm.

## Phòng tránh / bài học

Không build hay convert image trên node chạy mon.
