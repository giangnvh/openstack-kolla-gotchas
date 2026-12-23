# `openstack volume qos set` lên spec đang dùng ⇒ đổi SLA của mọi volume type cùng associate

> **Môi trường:** OpenStack 2025.1 · Cinder QoS `back-end` trên RBD · **Mức độ:** cao · **Gặp lần đầu:** 08/2026

## Triệu chứng

Sửa QoS cho một type, type khác đổi theo. Không cảnh báo.

## Nguyên nhân gốc

Một QoS spec associate được với nhiều volume type.

## Cách kiểm tra

```bash
openstack volume qos list                      # có cột associations
openstack volume qos show <spec> -c associations
```

## Cách sửa

Tạo spec mới rồi re-associate, không sửa spec cũ:

```bash
openstack volume qos create --consumer back-end \
  --property total_iops_sec=5000 --property total_bytes_sec=400000000 io-5000-tp-400
openstack volume qos associate io-5000-tp-400 <type>     # tham số vị trí, không có --volume-type
openstack volume qos show <spec-cu> -c associations      # spec cũ không đổi
```

## Phòng tránh / bài học

QoS thật nằm trên image RBD, ghi lúc tạo/retype. Luôn verify bằng `rbd config image list`.
