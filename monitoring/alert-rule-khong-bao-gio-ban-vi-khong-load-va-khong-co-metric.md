# Viết 9 alert HA mà không cái nào bắn ⇒ file không được load, và metric cũng không tồn tại

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · Prometheus · Pacemaker · **Mức độ:** cao · **Gặp lần đầu:** 09/2026

## Triệu chứng
Cụm phụ thuộc hoàn toàn vào fence IPMI nhưng không có cảnh báo nào cho Pacemaker node offline, split-brain, stonith fail hay BMC không tới được. File rule đã có từ 4 tháng trước.

## Nguyên nhân gốc
1. Rule đặt ở `prometheus/alerts/*.yml`: thư mục con và đuôi `.yml`. Kolla chỉ nhặt `*.rules` (không đệ quy) nên Prometheus chưa từng load.
2. Sửa chỗ đặt cũng vô ích: metric không tồn tại (`pacemaker_nodes_online`, `corosync_ring_errors_total` đều 0 series vì không có exporter; job `ipmi-bmc`, `masakari-api` không có).

## Cách kiểm tra
```bash
# rule đã load chưa
curl -s --user "admin:$PASS" 'http://10.0.0.10:9091/api/v1/rules' | jq -r '.data.groups[].name'
# metric trong rule có series không
curl -s --user "admin:$PASS" 'http://10.0.0.10:9091/api/v1/query?query=count(pacemaker_node_online)'
```

## Cách sửa
Không cần thêm container exporter:

| Nhu cầu | Cách làm |
|---|---|
| `pacemaker_*`, `corosync_*`, trạng thái container Masakari | script đọc `crm_mon -X`, `corosync-cfgtool -s`, `docker inspect`, ghi textfile collector, cron mỗi phút trên 3 control |
| BMC sống | blackbox ICMP tới IP BMC (lấy từ `pcs stonith config`) |
| Rule | viết lại theo metric **có thật**, lưu thành `prometheus/<ten>.rules` |

Rồi `reconfigure --tags prometheus`, `promtool check rules`.

Rule đáng có: stonith bị disable, maintenance-mode quên gỡ, probe resource failed, BMC unreachable, và **dead-man** khi metric HA ngừng cập nhật.

## Phòng tránh / bài học
- Sau khi thêm rule, verify series tồn tại và nhóm rule đã load.
- Chạy script trên cả 3 control để không mất góc nhìn khi một node chết; khi đó rule phải gộp `min()`/`max()`, nếu không một sự việc bắn ba lần.
- Nếu script truyền `crm_mon -X` qua biến môi trường, XML lớn hơn 128 KiB sẽ làm script chết `Argument list too long`. Dùng file tạm.
