# `bluestore_cache_kv_ratio` thấp hơn default ⇒ HDD rảnh mà OSD vẫn slow op hàng chục giây

> **Môi trường:** Ceph Squid 19.2 (cephadm) · HCI, HDD OSD 4 TB + DB trên SSD · `osd_memory_target` cố định 4G · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng

- `HEALTH_WARN 12 OSD(s) experiencing slow operations in BlueStore`.
- Một OSD có 3248 dòng slow op trong 48 giờ, `submit_transact` tới **18,9 s**.
- Ổ đĩa lại rảnh: lúc OSD báo slow op 5–7 s, util chỉ 0–37 %, `w_await` 12–38 ms.
- Thread `tp_osd_tp` chiếm 99 % CPU. Op xếp hàng chờ 12,1 s, xử lý thật chỉ 0,1 s.

## Nguyên nhân gốc

Script tuning của chúng tôi có hai dòng, kèm comment "ưu tiên meta + kv":

```bash
ceph config set osd bluestore_cache_kv_ratio 0.2
ceph config set osd bluestore_cache_meta_ratio 0.4
```

Default của Squid là **kv 0.45 / meta 0.45 / kv_onode 0.04**. Vậy 0.2 không ưu tiên gì cả, nó **cắt cache RocksDB còn chưa tới một nửa**. Ratio vẫn có hiệu lực dưới `bluestore_cache_autotune=true`.

Hậu quả: bloom filter bị đẩy khỏi block cache. Mỗi lần tra metadata phải đọc lại filter từ SST và tính lại checksum (`perf`: 68 % thời gian trong `pread` gọi từ `RocksDBStore::get → ReadFilterBlock → VerifyBlockChecksum`).

Block cache kv đo được 176 MB (OSD khoẻ 304–352 MB).

Lỗi chỉ lộ sau nhiều tháng, khi working set RocksDB lớn lên: tải ghi HDD tăng từ 0,5 lên 25–48 MB/s, có snapshot backup (ghi thành copy-on-write), và [compression blob 8K](compression-aggressive-tren-pool-hdd.md) làm metadata phình.

## Cách kiểm tra

```bash
ceph config help bluestore_cache_kv_ratio
ceph config dump | grep -E "cache_(kv|meta)_ratio"
ceph tell osd.9 perf dump rocksdb | jq .rocksdb.get_latency
ceph tell osd.9 dump_historic_slow_ops
```

`ceph osd perf` chỉ cho biết OSD nào chậm, không cho biết vì sao. Dùng `perf top` hoặc `perf record` trên tiến trình OSD.

## Cách sửa

Đổi lúc chạy, không restart, có tác dụng trong vài phút:

```bash
ceph config rm osd bluestore_cache_kv_ratio
ceph config rm osd bluestore_cache_meta_ratio
```

Verify bằng latency trong cửa sổ 30 s: lấy delta `sum/avgcount`, **đừng** đọc `avgtime` luỹ tiến. Sau sửa, `rocksdb get` còn 0,085–0,094 ms.

`BLUESTORE_SLOW_OP_ALERT` còn giữ 24 giờ (`bluestore_slow_ops_warn_lifetime`), đừng dùng nó làm tiêu chí "đã hết".

## Phòng tránh / bài học

- "Ratio" trong BlueStore là tỉ lệ của một chiếc bánh cố định, không phải mức ưu tiên.
- Muốn RocksDB nhiều cache hơn thì tăng `osd_memory_target` (có thể riêng cho `osd/class:hdd`).
