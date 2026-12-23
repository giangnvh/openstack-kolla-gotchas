# RabbitMQ `BOOT FAILED ... emfile` sau reboot host ⇒ container chạy với nofile 1024

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 2025.1/21.x · Ubuntu 24.04 · image `quay.io/openstack.kolla/*:2025.1-ubuntu-noble` · **Mức độ:** cao · **Gặp lần đầu:** 05/2026

**Trạng thái upstream:** nguồn chưa ghi nhận role rabbitmq có ulimit mặc định; dùng override.

## Triệu chứng
```
BOOT FAILED
exit:{error,{could_not_read_defs,{"/etc/rabbitmq/definitions.json",emfile}}}
```
`rabbitmqctl status` báo app không chạy; Nova, Cinder, Neutron, Heat unhealthy do mất AMQP.

## Nguyên nhân gốc
Role rabbitmq không đặt ulimit, container nhận soft nofile=1024 của Docker. Lúc cold boot, RabbitMQ 4.0 mở đồng thời `definitions.json`, DB Mnesia/Khepri, stream và vượt giới hạn.

## Cách kiểm tra
```bash
docker exec rabbitmq cat /proc/1/limits | grep -i nofile
```

## Cách sửa
`globals.yml`:
```yaml
rabbitmq_dimensions:
  ulimits:
    nofile:
      soft: 524288
      hard: 524288
```
```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags rabbitmq
docker exec rabbitmq rabbitmqctl status | grep -A 2 "File Descriptors"   # limit: 524191
```
Nếu precheck `list_policies` fail trên một control (app chưa lên) thì play bị abort và control khác chưa được tạo lại. Đợi container đã đổi ulimit healthy rồi chạy lại.

## Tham khảo
- https://opendev.org/openstack/kolla-ansible/src/branch/stable/2025.1/ansible/roles/rabbitmq/defaults/main.yml
