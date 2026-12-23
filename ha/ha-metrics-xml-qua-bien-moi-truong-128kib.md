# Truyền `crm_mon -X` qua biến môi trường ⇒ vượt 128 KiB, mất toàn bộ metric Pacemaker mà không ai biết

> **Môi trường:** Pacemaker · script tự viết xuất textfile cho node_exporter · **Mức độ:** cao (mù cảnh báo) · **Gặp lần đầu:** 12/2026

## Triệu chứng

Ngay sau khi thêm node thứ 15, file metric trên cả 3 control mất toàn bộ `pacemaker_node_*` và `pacemaker_resource_*`. File vẫn cập nhật mỗi phút nên dead-man switch vẫn xanh. Cron đẩy lỗi vào `/dev/null`. Alert node offline không thể bắn.

## Nguyên nhân gốc

```bash
XML="$xml" python3 - <<'PYEOF'
```

Linux giới hạn **mỗi** chuỗi argv/env ở `MAX_ARG_STRLEN` = 128 KiB. XML đã lên 144.873 byte (15 remote, 15 stonith, 15 probe và 190 `fence_event` lịch sử). `execve` trả `E2BIG`: `Argument list too long`.

## Cách kiểm tra

```bash
crm_mon -X | wc -c
grep -c ^pacemaker_node_online /var/lib/node_exporter/ha_cluster.prom   # = số control + số remote
```

## Cách sửa

Ghi XML ra file tạm (quyền 600), đọc file, xoá ngay:

```bash
f=$(mktemp /run/ha-metrics.XXXXXX.xml)
crm_mon -X > "$f"
XML_FILE="$f" python3 parse.py     # ET.parse(os.environ['XML_FILE'])
rm -f "$f"
```

## Phòng tránh / bài học

- Output trạng thái cụm lớn dần theo số node và lịch sử: dùng stdin hoặc file.
- Cảnh báo cả khi metric **vắng** (`absent()`), không chỉ khi timestamp cũ.
