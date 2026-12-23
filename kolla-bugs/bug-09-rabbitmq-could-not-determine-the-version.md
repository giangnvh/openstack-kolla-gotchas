# `Could not determine the version of the RabbitMQ server` ⇒ kiểm hostname của node trước khi đổ cho transient

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 2025.1/21.x · Ubuntu 24.04 · image `quay.io/openstack.kolla/*:2025.1-ubuntu-noble` · **Mức độ:** trung bình · **Gặp lần đầu:** 06/2026

**Trạng thái upstream:** không phải bug đã được xác nhận. Module `community.rabbitmq.rabbitmq_user` không retry khi dò version. Ca tái diễn nhiều nhất có nguyên nhân xác định là **hostname sai**, không phải lỗi upstream.

## Triệu chứng
`reconfigure --tags nova` fail ở `service-rabbitmq : Ensure RabbitMQ users exist`, hết retry. Cluster RabbitMQ vẫn khoẻ, `rabbitmqctl status` chạy tay OK. Task có `no_log: True` nên không thấy stderr.

## Nguyên nhân gốc
Module chạy trong `kolla_toolbox`, gọi `rabbitmqctl -n rabbit@<hostname> status --formatter json`; rc≠0 là `fail`.

- **Ca deterministic:** hostname của control01 bị đổi thành `localhost` lúc đang chạy (thao tác `hostnamectl`/script một lần). Module dựng `rabbit@localhost`, node không tồn tại, fail **mọi** retry. Nới retry vô dụng.
- **Ca transient (giả thuyết, chưa chứng minh):** nova import role này 4 lần (RPC/NOTIFY × cell0/cell1); lúc reconfigure có churn AMQP, `status` có thể fail thoáng qua.

## Cách kiểm tra
Việc đầu tiên, so hostname với nodename thật:
```bash
hostname                                            # phải là control01
docker exec rabbitmq rabbitmqctl eval 'node().'     # rabbit@control01
HN=$(hostname); docker exec -u rabbitmq kolla_toolbox rabbitmqctl -q -n "rabbit@$HN" status --formatter json; echo rc=$?
```
Dùng `$(hostname)`, **đừng hardcode** `control01` khi reproduce, nếu không lệnh luôn pass và che mất lỗi.

## Cách sửa
```bash
hostnamectl set-hostname control01
kolla-ansible reconfigure -i /etc/kolla/multinode --tags nova
```
Nếu hostname đúng mà vẫn fail: chạy lại; hoặc tăng `service_rabbitmq_retries` / `service_rabbitmq_delay`; hoặc, khi user/vhost đã tồn tại sẵn, `--skip-tags service-rabbitmq`.

## Phòng tránh / bài học
`systemctl is-enabled cloud-init` trả `enabled` kể cả khi đã tắt bằng `/etc/cloud/cloud-init.disabled`. Kiểm file marker.

## Tham khảo
- https://github.com/ansible-collections/community.rabbitmq/blob/main/plugins/modules/rabbitmq_user.py
- https://opendev.org/openstack/kolla-ansible/src/branch/stable/2025.1/ansible/roles/service-rabbitmq/tasks/main.yml
