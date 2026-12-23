# "Trần IOPS" tính tay bị sai, và chart IOPS pool có gai hàng chục triệu khi PG remap

> **Môi trường:** Ceph Squid 19.2 · Prometheus · HDD OSD có DB trên SSD · **Mức độ:** trung bình · **Gặp lần đầu:** 11/2026

## Triệu chứng

- Pool HDD chạy tới 4.700 IOPS ghi, gấp 2,5 lần "trần" tính tay (1.800), mà commit latency vẫn phẳng 7–10 ms.
- Chart IOPS pool có đỉnh giả tới **28,5 triệu IOPS**.
- `ceph-exporter` có `up=1` nhưng gần như không có metric OSD.

## Nguyên nhân gốc

- Công thức `số OSD × IOPS mỗi OSD ÷ 3` không đúng với HDD có DB trên SSD.
- Counter `ceph_pool_rd`/`ceph_pool_wr` **tụt** khi PG remap. `rate()` coi đó là counter reset.
- Daemon `ceph-exporter` cũ thiếu mount `/var/run/ceph/<fsid>`, không thấy admin socket của OSD.

## Cách kiểm tra

```bash
ceph orch ps --daemon-type ceph-exporter
curl -s <host>:9926/metrics | grep -c ^ceph_osd
```

## Cách sửa

Lọc series vừa bị reset (nhớ bọc ngoặc nếu nhân tiếp, vì `unless` ưu tiên thấp hơn `*`):

```promql
(rate(ceph_pool_wr[2m]) unless on(pool_id) (resets(ceph_pool_wr[20m]) > 0))
```

Exporter rỗng:

```bash
ceph orch daemon redeploy ceph-exporter.<host>
```

## Phòng tránh / bài học

- Ngưỡng thật đọc từ **đồ thị latency theo IOPS**: tìm điểm gãy.
- Đặt alert cho trường hợp exporter trả rỗng, đừng chỉ nhìn `up`.
