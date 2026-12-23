# ProxySQL không start: `KeyError: 'schemaname'` ⇒ script trong image không hiểu rule theo `username`

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 2025.1/21.x · Ubuntu 24.04 · image `quay.io/openstack.kolla/*:2025.1-ubuntu-noble` · **Mức độ:** cao · **Gặp lần đầu:** 04/2026

**Trạng thái upstream:** `stable/2025.1` chưa fix (kiểm 09/2026). Đã fix từ `stable/2025.2`.

## Triệu chứng
Deploy fail ở `loadbalancer : Wait for backup proxysql to start` (timeout cổng 6032). `docker logs proxysql`:
```
File "/usr/local/bin/kolla_proxysql_config_sync", line 96, in _rules_sanity
    if rule['schemaname'] not in rules_added:
KeyError: 'schemaname'
```

## Nguyên nhân gốc
Template `roles/proxysql-config/templates/rules.yaml.j2` của kolla-ansible sinh 2 rule mỗi service: một theo `schemaname`, một theo `username` (**không có** `schemaname`). Script `kolla_proxysql_config_sync` trong image (repo **kolla**) truy cập thẳng `rule['schemaname']`.

## Cách kiểm tra
```bash
docker exec proxysql sed -n '/_rules_sanity/,/_write_dict/p' /usr/local/bin/kolla_proxysql_config_sync | grep -c username
# >0 = bản đã vá / đã fix;  0 = bản lỗi
```

## Cách sửa
Build image đè script, dedup theo `schemaname` **hoặc** `username`:

```dockerfile
FROM quay.io/openstack.kolla/proxysql:2025.1-ubuntu-noble
COPY --chmod=0755 kolla_proxysql_config_sync /usr/local/bin/kolla_proxysql_config_sync
```
```python
def _rules_sanity(self):
    rules_added = list()
    rules = list()
    rule_id = 1
    for rule in self.config['mysql_query_rules']:
        key = ('schemaname', rule['schemaname']) if 'schemaname' in rule \
            else ('username', rule['username']) if 'username' in rule \
            else None
        if key is None:
            LOG.warning("Rule has neither schemaname nor username, "
                        "skipping: {}".format(rule))
            continue
        if key not in rules_added:
            rules_added.append(key)
            rule['rule_id'] = rule_id
            rules.append(rule)
            rule_id += 1
        else:
            LOG.warning("Rule with {}={} already exist, ignoring."
                        .format(key[0], key[1]))
    self.config['mysql_query_rules'] = rules
```
Build một lần, đưa sang các control bằng `docker save | ssh <host> docker load`.

Khi lên 2025.2+: bỏ image tự build, pull image upstream (đường dẫn script đổi từ `docker/proxysql/proxysql/` sang `docker/proxysql/`), verify bằng lệnh `grep` ở trên trước.

## Phòng tránh / bài học
- Nếu tag image vá **trùng tên upstream**, nhìn tag không phân biệt được. So **image ID**, gắn thêm tag phụ (ví dụ `local/proxysql-patched:2025.1`), và **không `docker pull`** tag đó (sẽ đè mất bản vá).
- ProxySQL cluster mode không sync user giữa các node. Thêm service mới mà gặp `Access denied for user` thì kiểm user trong ProxySQL runtime cả 3 node, `default_hostgroup=0` (writer).

## Tham khảo
- https://opendev.org/openstack/kolla/src/branch/stable/2025.1
- https://bugs.launchpad.net/kolla/+bugs?field.searchtext=proxysql+schemaname
- https://review.opendev.org/q/project:openstack/kolla+proxysql+schemaname
