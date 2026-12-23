# `reconfigure --tags hacluster` làm remote flap ⇒ Masakari tưởng nhiều node chết, khoá hết host

> **Môi trường:** OpenStack 2025.1 · Kolla-Ansible 21.x · Masakari hostmonitor · Pacemaker remote · **Mức độ:** cao · **Gặp lần đầu:** 06/2026

## Triệu chứng

- `masakari-engine` log đầy `Compute service of computeXX is still in use (HTTP 400)`.
- Cả 5 host thành `on_maintenance=True`, 4 `nova-compute` bị `disabled`.
- VM không bị dời, nhưng mọi lỗi thật sau đó bị Masakari bỏ qua (409).

## Nguyên nhân gốc

Reconfigure **recreate** container `hacluster_pacemaker`. Mọi remote node flap OFFLINE vài giây. `masakari-hostmonitor` poll membership, tưởng node chết và gửi `host_failure`.

## Cách kiểm tra

```bash
openstack segment host list <segment>
openstack compute service list --service nova-compute
openstack notification list
```

## Cách sửa

Phòng trước:

```bash
docker exec hacluster_pacemaker pcs property set maintenance-mode=true
kolla-ansible reconfigure -i /etc/kolla/multinode --tags hacluster
```

Sau đó trả lại `maintenance-mode=false` và [`stonith-enabled=true`](reconfigure-hacluster-reset-stonith-enabled.md).

Đã lỡ, dọn cho từng host:

```bash
openstack compute service set --enable compute01 nova-compute
openstack segment host update <segment> compute01 --on_maintenance False
```

## Phòng tránh / bài học

- Mọi thao tác restart/recreate `pacemaker` hoặc `pacemaker_remote` đều làm trong `maintenance-mode`. Chúng tôi từng có khoảng 10 lượt node reboot dây chuyền vì quên.
- Sửa resource remote (`pcs resource update`) cũng làm restart kết nối, áp dụng cùng quy tắc.
