# Định đưa Prometheus TSDB lên NFS ⇒ không hỗ trợ, và biến đổi đường dẫn là no-op

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · Prometheus · **Mức độ:** trung bình · **Gặp lần đầu:** 09/2026

## Triệu chứng
Mount NFS `/data/prometheus` trên cả 3 control chưa bao giờ nhận một byte.

## Nguyên nhân gốc
`prometheus_datadir_volume` không phải biến của kolla. Data thật ở volume `prometheus_server` (kolla hardcode), tức `/var/lib/docker/volumes/prometheus_server/_data` trên node chạy Prometheus.

## Cách kiểm tra
```bash
du -sh /var/lib/docker/volumes/prometheus_server/_data
docker inspect prometheus_server --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'
```

## Cách sửa
Gỡ mount và dòng `/etc/fstab`. **Không** cố đưa TSDB lên NFS:
- Prometheus không hỗ trợ NFS (cần filesystem POSIX đầy đủ). Hỏng dữ liệu là mất toàn bộ lịch sử metric.
- NFS qua WAN vừa chậm vừa dễ treo.
- Mount `hard` tới server chết làm process treo D-state, `kill -9` không ăn, kể cả khi thư mục rỗng.

## Phòng tránh / bài học
Cần lưu dài hạn thì dùng remote-write (Thanos, Mimir, VictoriaMetrics) hoặc một Prometheus riêng federate chuỗi cần giữ, không đổi `--storage.tsdb.path` sang NFS.

## Tham khảo
- https://prometheus.io/docs/prometheus/latest/storage/
