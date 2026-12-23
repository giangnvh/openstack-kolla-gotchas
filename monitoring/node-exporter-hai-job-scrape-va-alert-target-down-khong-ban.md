# Số liệu trên compute gấp đôi, và alert "compute mất kết nối" không bao giờ bắn

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · Prometheus · node_exporter · Ceph · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng
- Compute có 6 ổ SSD nhưng dashboard hiện 12; băng thông/IOPS cấp node gấp đôi (18,1 so với 9,0 Mbit/s thật). Control vẫn đúng.
- Node mất scrape 4 phút do bị fence, `ComputeNodeUnreachable` không bắn.

## Nguyên nhân gốc
1. Một job tự thêm (`prometheus.yml.d/`) scrape lại đúng các compute mà job `node` của kolla đã scrape. Mỗi series có hai bản (khoảng 32.900 series thừa); mọi `sum`/`count` không lọc `job` đều gấp đôi.
2. Rule join nhãn từ chính target đã chết:
```promql
(up{job="node-compute"} == 0) * on(instance) group_left(nodename) node_uname_info{job="node"}
```
Node chết thì `node_uname_info` của nó stale ngay, phép nhân luôn rỗng.

## Cách kiểm tra
```bash
# một instance xuất hiện ở hơn 1 job
curl -sG --user "admin:$PASS" http://10.0.0.10:9091/api/v1/query \
  --data-urlencode 'query=count by (instance) (node_uname_info) > 1'
# rule đang lỗi đánh giá (không báo ở đâu khác)
curl -s --user "admin:$PASS" http://10.0.0.10:9091/api/v1/rules \
  | jq '[.data.groups[].rules[] | select(.health=="err") | .name]'
```

## Cách sửa
1. Gỡ job trùng trong `/etc/kolla/config` (cả bản sao trên control khác), chuyển alert sang `job="node"`, rồi `reconfigure --tags prometheus`.
2. Lấy nhãn từ quá khứ:
```promql
(up{job="node"} == 0) * on(instance) group_left(nodename)
  max by (instance, nodename) (last_over_time(node_uname_info{job="node", nodename!~"control.*"}[7d]))
```
Áp cho **mọi** alert "target down" cần nhãn từ chính target đó. Backtest 7 ngày khớp bản cũ, và giờ bắt được unreachable.

## Phòng tránh / bài học
- Cùng loại: `CephOSDDown` join `on(ceph_daemon)` báo `many-to-many` mỗi lần đánh giá sau khi Prometheus scrape thêm cụm Ceph thứ hai (cũng có `osd.0`…). Rule không bao giờ bắn, bỏ lỡ 2 đợt OSD down. Sửa thành `on(job, ceph_daemon)`. Sửa xong lộ ra 3 OSD đã down hơn 28 ngày.
- Soát `health=err` của rule định kỳ.
- Khi hiển thị số liệu, khử trùng bằng `max by` trước `sum`.
