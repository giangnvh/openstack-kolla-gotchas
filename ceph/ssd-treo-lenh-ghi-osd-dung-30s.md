# SSD treo một lệnh ghi ⇒ `task abort` + device reset, OSD đứng 30 giây mà không alert nào bắt

> **Môi trường:** Ceph Squid 19.2 · SSD SATA sau HBA SAS · **Mức độ:** trung bình · **Gặp lần đầu:** 10/2026

## Triệu chứng

- Một lệnh `Write(10)` không trả lời; 30 s sau kernel `task abort`, rồi `Power-on or device reset`, ổ sống lại.
- OSD: thread `osd_op_tp` `had timed out after 15s`, 269 dòng slow op, `_txc_committed_kv` **30,9 s**.
- VM có PG primary trên OSD đó đứng khoảng 30 s.
- `up` không đổi, container vẫn sống. SMART sạch.

## Nguyên nhân gốc

Lỗi ở ổ hoặc link/slot, không phải host: OSD khác cùng host bình thường, load/iowait/RAM bình thường.

## Cách kiểm tra

```bash
journalctl -k --since "<giờ>" | grep -E "task abort|device reset|timing out command"
journalctl -u ceph-<fsid>@osd.N.service --since "<giờ>" | grep -E "heartbeat_map|timed out"
ceph tell osd.N dump_historic_slow_ops | jq '.Ops | max_by(.duration) | {duration, description}'
```

## Cách sửa

Lần đầu: theo dõi. Lặp lại lần hai: đổi slot hoặc cáp. Lần ba: thay ổ.

## Phòng tránh / bài học

Chưa có metric cho `task abort`. Muốn có alert thì viết cron đếm dòng `task abort` trong `journalctl -k` ra textfile của node_exporter.
