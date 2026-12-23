# Deploy Masakari fail `ProxySQL Error: Access denied` ⇒ role cũ không sinh user/rules ProxySQL (đã fix ở 21.0.0)

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 2025.1/21.x · Ubuntu 24.04 · image `quay.io/openstack.kolla/*:2025.1-ubuntu-noble` · **Mức độ:** trung bình · **Gặp lần đầu:** 05/2026

**Trạng thái upstream:** **đã fix** trong kolla-ansible 21.0.0 (kiểm 07/2026). Bản đó đã có `masakari_database_shard`; không cần workaround nữa.

## Triệu chứng
```
sqlalchemy.exc.OperationalError: (1045, "ProxySQL Error: Access denied for user 'masakari'@'10.0.0.11' ...")
```

## Nguyên nhân gốc
Role proxysql không sinh `users/masakari.yaml` và `rules/masakari.yaml` như các service khác.

## Cách kiểm tra
```bash
grep -n masakari_database_shard /opt/kolla-ansible/share/kolla-ansible/ansible/roles/masakari/defaults/main.yml
# render ra thư mục tạm, không đụng container
kolla-ansible genconfig -i /etc/kolla/multinode -e node_config_directory=/tmp/verify
ls /tmp/verify/proxysql/users/masakari.yaml
rm -rf /tmp/verify
```
Phải chạy **full** `genconfig`. Dùng `-t masakari`/`-t proxysql` sẽ crash ở `haproxy-config` (task tạo thư mục không mang tag đó) và cho âm tính giả.

## Cách sửa (chỉ cho bản cũ)
Tạo hai file rồi reconfigure proxysql:
```yaml
# /etc/kolla/proxysql/users/masakari.yaml
mysql_users:
  - username: "masakari"
    password: <masakari_database_password>
    default_hostgroup: 0      # writer
    transaction_persistent: 1
    active: 1
```
```yaml
# /etc/kolla/proxysql/rules/masakari.yaml
mysql_query_rules:
  - schemaname: "masakari"
    destination_hostgroup: 0
    apply: 1
    active: 1
  - username: "masakari"
    destination_hostgroup: 0
    apply: 1
    active: 1
```
```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags proxysql
```

## Phòng tránh / bài học
Sau upgrade, soát lại các workaround cũ: cái đã thừa thì gỡ.
