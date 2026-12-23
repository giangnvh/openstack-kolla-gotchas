# Keystone crash khi start: `uwsgi: invalid option -- 'D'` ⇒ `-DFOREGROUND` của Apache bị truyền cho uwsgi

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 2025.1/21.x · Ubuntu 24.04 · image `quay.io/openstack.kolla/*:2025.1-ubuntu-noble` · **Mức độ:** cao · **Gặp lần đầu:** 04/2026

**Trạng thái upstream:** nguồn chưa ghi nhận đã fix tại thời điểm viết; cần workaround. Hãy kiểm template trước khi vá.

## Triệu chứng
`keystone : Creating admin project, user, role...` fail `container ... is not running`. `docker logs keystone`:
```
+ exec uwsgi /etc/keystone/keystone-api-uwsgi.ini -DFOREGROUND
uwsgi: invalid option -- 'D'
getopt_long() error
```

## Nguyên nhân gốc
`roles/keystone/templates/keystone-startup.sh.j2` kết thúc bằng `exec {{ keystone_cmd }} $@`. Entrypoint của base image truyền `-DFOREGROUND` (cờ của httpd) vào `$@`. Với `keystone_wsgi_provider: uwsgi` (mặc định) thì uwsgi nhận cờ lạ và thoát.

## Cách kiểm tra
```bash
tail -1 /opt/kolla-ansible/share/kolla-ansible/ansible/roles/keystone/templates/keystone-startup.sh.j2
docker logs keystone 2>&1 | tail
```

## Cách sửa
Bỏ `$@`:
```jinja
exec {{ keystone_cmd }}
```
Sửa template trên deploy node; nếu cần chạy ngay thì sửa cả file đã render `/etc/kolla/keystone/keystone-startup.sh` trên 3 control. Template bị ghi đè khi cài lại/upgrade kolla-ansible, nhớ vá lại.

## Tham khảo
- https://opendev.org/openstack/kolla-ansible/raw/branch/stable/2025.1/ansible/roles/keystone/templates/keystone-startup.sh.j2
- https://bugs.launchpad.net/kolla-ansible/+bugs?field.searchtext=keystone+uwsgi+DFOREGROUND
