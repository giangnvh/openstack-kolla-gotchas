# Octavia API 500 mọi request: `No module named 'octavia.wsgi'` ⇒ role và image lệch nhau

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 2025.1/21.x · Ubuntu 24.04 · image `quay.io/openstack.kolla/*:2025.1-ubuntu-noble` · **Mức độ:** cao · **Gặp lần đầu:** 09/2026

**Trạng thái upstream:** nguồn chưa ghi nhận đã fix (kolla-ansible 21.0.0, image octavia 16.0.2.dev14); cần patch role. Kiểm lại trước khi vá.

## Triệu chứng
- `octavia_api` `Up (unhealthy)`, không crash, uwsgi bind đúng IP.
- Mọi request `500` trong khoảng 0,0006 s.
- Đầu file `octavia-api-uwsgi.log` (dùng `head`, không `tail`, không có `Traceback`):
```
ModuleNotFoundError: No module named 'octavia.wsgi'
*** no app loaded. going in full dynamic mode ***
```
LBaaS đã chết âm thầm **hơn 2 tháng** trước khi được phát hiện.

## Nguyên nhân gốc
`roles/octavia/defaults/main.yml` khai `wsgi: "octavia.wsgi.api:application"`, sinh `module = ...` trong ini. Image Octavia 16.x không có package `octavia/wsgi/`; nó cung cấp script `wsgi_scripts` là `/var/lib/kolla/venv/bin/octavia-wsgi`. Chỉ nhánh `uwsgi` (mặc định) lỗi, nhánh `apache` không.

## Cách kiểm tra
```bash
docker inspect --format '{{json .State.Health}}' octavia_api
docker exec octavia_api ls /var/lib/kolla/venv/lib/python3.12/site-packages/octavia/wsgi   # không tồn tại
docker exec octavia_api ls -la /var/lib/kolla/venv/bin/octavia-wsgi                         # có
```
`curl: (7)` (không kết nối được) là lỗi bind; `curl: (22)` với 500 là lỗi nạp app.

## Cách sửa
Patch `roles/octavia/tasks/config.yml`:
```diff
--- ansible/roles/octavia/tasks/config.yml.orig
+++ ansible/roles/octavia/tasks/config.yml
@@ -78,7 +78,7 @@
     service_name: "octavia-api"
     service_uwsgi_config_http_port: "{{ octavia_api_listen_port }}"
     service_uwsgi_config_log_file_chmod: "644"
-    service_uwsgi_config_module: "{{ service.wsgi }}"
+    service_uwsgi_config_wsgi_file: "/var/lib/kolla/venv/bin/octavia-wsgi"
     service_uwsgi_config_tls_backend: "{{ octavia_enable_tls_backend | bool }}"
```
Sửa nóng trên từng control, không chờ reconfigure:
```bash
sed -i 's|^module = octavia\.wsgi\.api:application$|wsgi-file = /var/lib/kolla/venv/bin/octavia-wsgi|' \
  /etc/kolla/octavia-api/octavia-api-uwsgi.ini
docker restart octavia_api
tail -5 /var/log/kolla/octavia/octavia-api-uwsgi.log | grep "WSGI app"
openstack loadbalancer list
```
Bỏ patch khi image có `octavia/wsgi/`.

## Phòng tránh / bài học
- `FailingStreak` của healthcheck reset khi container restart. Mốc bắt đầu lỗi lấy từ dòng 500 đầu tiên trong log và mtime file ini.
- Giám sát request thật vào API, không chỉ trạng thái container.
