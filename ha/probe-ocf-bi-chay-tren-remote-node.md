# Resource probe bị đẩy xuống remote node ⇒ `Stopped (not installed)` hoặc deadlock sau fence

> **Môi trường:** Pacemaker + pacemaker_remote trong container · pcs 0.11 · resource OCF tự viết · **Mức độ:** trung bình · **Gặp lần đầu:** 05/2026

## Triệu chứng

- Probe `Stopped (not installed)` vĩnh viễn.
- Sau fence: `FAILED computeXX (blocked)`, `Not connected to remote executor`.
- `pcs constraint location add ... score=-INFINITY` báo `invalid score`, probe không có constraint.

## Nguyên nhân gốc

Script OCF chỉ có trong container trên control. Không có constraint đủ chặt thì Pacemaker vẫn dò và xếp probe lên remote node. Nếu `probe-<node>` chạy đúng trên node bị fence thì không stop được vì executor đã chết.

`pcs constraint location <res> avoids <node>` không hỗ trợ `resource-discovery=never`. Cú pháp `add` nhận điểm là **tham số vị trí**.

## Cách sửa

Mỗi probe phải tránh **mọi** remote node, không chỉ node của nó:

```bash
pcs constraint location add <id> probe-compute01 compute02 -INFINITY resource-discovery=never
pcs constraint location | grep probe-
```

Thêm node mới thì phải thêm constraint chéo cho cả probe cũ lẫn mới.

Đã kẹt deadlock: restart `hacluster_pacemaker` trên đúng control đang báo FAILED, chờ rejoin, rồi `pcs resource cleanup`.

## Phòng tránh / bài học

Sau khi thêm resource, chạy `pcs constraint location` và đếm số dòng cho từng probe.
