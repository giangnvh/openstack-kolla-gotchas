# cinder-backup `down` nhưng container `healthy`: hết fd khi xoá/tạo nhiều backup song song

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 2025.1/21.x · Ubuntu 24.04 · image `quay.io/openstack.kolla/*:2025.1-ubuntu-noble` · Cinder backup sang cụm Ceph riêng · **Mức độ:** cao · **Gặp lần đầu:** 11/2026

**Trạng thái upstream:** nguồn chưa ghi nhận role cinder có ulimit mặc định; dùng override.

## Triệu chứng
- `openstack volume service list` báo cinder-backup `down`; container `Up (healthy)`, log ngừng ghi.
- Log: `[Errno 24] Too many open files`, kể cả khi nối MySQL.
- 13 backup kẹt `deleting` (13 lệnh xoá gửi cùng lúc), 9 kẹt `creating`, 9 volume kẹt `backing-up`.
- Tiến trình mở **1024/1024 fd**: 873 socket tới OSD + 13 tới mon của cụm Ceph backup.

## Nguyên nhân gốc
Container nhận soft nofile=1024. Mỗi thao tác backup/xoá mở một RADOS client riêng, nối lười tới từng OSD (cụm đích 73 OSD, khoảng 70 socket mỗi op). 13 op song song là chạm trần: messenger không mở được socket mới, op treo vô hạn, DB không nối được nên heartbeat mất. (Cơ chế "op treo vì hết fd" là suy luận khớp số liệu, chưa lấy được stack.)

Healthcheck kolla chỉ kiểm socket AMQP nên vẫn `healthy`.

## Cách kiểm tra
```bash
openstack volume service list --service cinder-backup
P=$(docker top cinder_backup -eo pid,cmd | awk '/bin\/cinder-backup/{print $1}')
grep "open files" /proc/$P/limits
ls /proc/$P/fd | wc -l
```

## Cách sửa
```yaml
cinder_backup_dimensions:
  ulimits:
    nofile:
      soft: 65536
      hard: 65536
```
```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags cinder --limit storage
docker inspect -f '{{.HostConfig.Ulimits}}' cinder_backup
```
Trong HCI, bật maintenance Pacemaker cho node trước khi chạy. Chỉ `cinder_backup` bị tạo lại.

**Nâng trần trước rồi mới restart:** lúc khởi động, `init_host` tự chạy lại mọi backup `deleting`. Restart với trần 1024 sẽ treo lại. Sau khi nâng, 13 lệnh xoá xong trong khoảng 1 giây.

### Dọn backup kẹt khi `service` là NULL
- Backup hỏng trước khi gán driver có `service` NULL: `reset_status` trả 202 nhưng trạng thái giữ nguyên `creating`.
- Reset còn ghi lại `backups.host` sang node khác; ghi lại host trước.
- Force delete không dùng được (driver Ceph `support_force_delete = False`).
- Cách đã làm: **sao lưu DB trước**, rồi
```sql
UPDATE cinder.backups SET status='error'
 WHERE id IN (...) AND status='creating' AND service IS NULL AND deleted=0;
```
sau đó `openstack volume backup delete <backup-id>`. Volume kẹt `backing-up`: `openstack volume set --state in-use <volume-id>` (cho volume đang gắn VM).

## Phòng tránh / bài học
Tin `openstack volume service list`, không tin `docker ps`.

## Tham khảo
- https://opendev.org/openstack/kolla-ansible/src/branch/stable/2025.1/ansible/roles/cinder/defaults/main.yml
