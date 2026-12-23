# Đặt `osd_op_num_shards` ở scope `osd` ⇒ HDD OSD chạy 8 shard, IOPS 4K thấp bất thường

> **Môi trường:** Ceph Squid 19.2 · cụm lẫn HDD và SSD OSD · **Mức độ:** trung bình · **Gặp lần đầu:** 2026

## Triệu chứng

HDD OSD có IOPS 4K thấp bất thường.

## Nguyên nhân gốc

`osd_op_num_shards` đặt ở scope `osd` sẽ **đè** cả hai giá trị theo loại đĩa: `osd_op_num_shards_hdd=1` và `osd_op_num_shards_ssd=8`. HDD chạy 8 op shard, 8 hàng đợi song song tranh một đầu đọc vật lý, sinh seek storm.

## Cách kiểm tra

```bash
ceph config dump | grep osd_op_num_shards   # có dòng scope=osd (không phải osd/class:hdd) là sai
```

## Cách sửa

```bash
ceph config rm osd osd_op_num_shards
ceph config rm osd osd_op_num_threads_per_shard
# có hiệu lực sau khi restart OSD
```

## Phòng tránh / bài học

Đừng đặt tham số có biến thể `_hdd`/`_ssd` ở dạng chung trong script tuning. Chỉ SSD hưởng lợi từ nhiều shard.
