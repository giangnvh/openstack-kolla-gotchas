# 1/5 request trả HTTP 500 vĩnh viễn, HAProxy vẫn UP ⇒ uwsgi worker không nạp được app

> **Môi trường:** OpenStack 2025.1 · Kolla (API chạy uwsgi) · Galera · HAProxy · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng

- `POST /v2.1/servers` thỉnh thoảng 500, body 21 byte (không phải JSON lỗi của Nova).
- 1.321 lần 500 trong một ngày, gần như tất cả ở một control.
- `nova-api.log` **không có** dòng nào của request lỗi.
- uwsgi log: `--- no python application found, check your startup logs for errors ---`.
- Backend HAProxy nhấp nháy `UP 4/5`, không bao giờ DOWN. 12 giờ không ai thấy.

## Nguyên nhân gốc

Control reboot đúng lúc DB chưa dùng được. Một trong 5 worker fork ra, nạp app fail, nhưng uwsgi để worker sống không có app (`app: -1`). uwsgi chỉ respawn worker khi nó chết.

## Cách kiểm tra

```bash
grep -a -c "app: -1" /var/log/kolla/nova/nova-api-uwsgi.log
grep -a "app: -1" /var/log/kolla/nova/nova-api-uwsgi.log | grep -o "pid: [0-9]*" | sort | uniq -c
```

Một pid cố định = worker hỏng. Kiểm cả keystone, placement, cinder_api, glance_api, masakari_api, octavia_api. Chú ý dòng cũ trong log có thể là lịch sử.

## Cách sửa

```bash
docker restart nova_api      # trên node đó, còn 2 backend phục vụ
```

## Phòng tránh / bài học

- Sau mỗi lần reboot control, quét `app: -1` trước khi tin "healthy".
- Alert theo tỉ lệ 5xx của từng backend trong HAProxy, không chỉ trạng thái UP/DOWN.
- Có thể thêm `need-app = true` vào cấu hình uwsgi để uwsgi thoát thay vì phục vụ 500. Chúng tôi **chưa** áp và chưa test.
