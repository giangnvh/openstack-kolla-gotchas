# Horizon 502 chập chờn dù container `healthy` ⇒ uwsgi rò fd, chạm trần 1024

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 2025.1/21.x · Ubuntu 24.04 · image `quay.io/openstack.kolla/*:2025.1-ubuntu-noble` · **Mức độ:** trung bình · **Gặp lần đầu:** 06/2026

**Trạng thái upstream:** nguồn chưa ghi nhận đã fix; dùng override ulimit. Nguồn rò fd chưa được truy ra.

## Triệu chứng
- F5 lúc được lúc `502 Bad Gateway`.
- `docker ps` healthy, `curl http://<control>:8080/` trả `302`, HAProxy `L7OK`.
- Log `horizon-uwsgi.log`: `OSError: [Errno 24] Too many open files: '.../500.html'`.

## Nguyên nhân gốc
Container nhận soft nofile=1024. Worker uwsgi rò fd (template, socket tới keystone/memcached) theo uptime. Sau khoảng 2 tuần: worker 953–1022/1024 fd. Healthcheck chỉ nhận redirect 302, không mở template nên luôn pass.

## Cách kiểm tra
```bash
pid=$(pgrep -f "uwsgi.*horizon" | head -1)
awk '/open files/{print "soft="$4}' /proc/$pid/limits
for p in $(pgrep -f "uwsgi.*horizon"); do ls /proc/$p/fd | wc -l; done
```
uwsgi ghi timestamp **UTC**, `tail` trông như log "đứng" mấy tiếng. Đối chiếu `date -u`.

## Cách sửa
```yaml
horizon_dimensions:
  ulimits:
    nofile:
      soft: 65536
      hard: 65536
```
```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags horizon
```
Phải đúng tên biến `horizon_dimensions`; đặt biến của service khác thì kolla không tạo lại container.

## Phòng tránh / bài học
Restart chỉ reset tạm, nâng trần chỉ kéo dài chu kỳ. Đừng tin "healthy" + 302; giám sát request thật.

## Tham khảo
- https://opendev.org/openstack/kolla-ansible/src/branch/stable/2025.1/ansible/roles/horizon/defaults/main.yml
