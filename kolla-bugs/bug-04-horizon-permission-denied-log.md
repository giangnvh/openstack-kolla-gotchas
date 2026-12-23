# Horizon exit ngay sau start: `Permission denied` log uwsgi ⇒ `config.json` thiếu khối `permissions`

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 2025.1/21.x · Ubuntu 24.04 · image `quay.io/openstack.kolla/*:2025.1-ubuntu-noble` · **Mức độ:** cao · **Gặp lần đầu:** 04/2026

**Trạng thái upstream:** nguồn chưa ghi nhận đã fix; cần vá template. Kiểm lại trước khi vá.

## Triệu chứng
```
open("/var/log/kolla/horizon/horizon-uwsgi.log"): Permission denied [core/logging.c line 288]
```

## Nguyên nhân gốc
`roles/horizon/templates/horizon.json.j2` không có khối `permissions`, nên `kolla_set_configs` không chown thư mục log. Thư mục vẫn là `root:kolla` trong khi uwsgi chạy dưới user `horizon` (uid 42420).

## Cách kiểm tra
```bash
grep -n permissions /opt/kolla-ansible/share/kolla-ansible/ansible/roles/horizon/templates/horizon.json.j2
docker ps -a | grep horizon
```

## Cách sửa
```diff
-    ]
-}
+    ],
+    "permissions": [
+        {
+            "path": "/var/log/kolla",
+            "owner": "horizon:kolla"
+        }
+    ]
+}
```
```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags horizon
```

## Tham khảo
- https://opendev.org/openstack/kolla-ansible/raw/branch/stable/2025.1/ansible/roles/horizon/templates/horizon.json.j2
- https://bugs.launchpad.net/kolla-ansible/+bugs?field.searchtext=horizon+permission+log
