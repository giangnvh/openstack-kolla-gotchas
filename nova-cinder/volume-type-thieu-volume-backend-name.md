# Volume type "high performance" thiếu `volume_backend_name` ⇒ 57/57 volume nằm trên HDD

> **Môi trường:** OpenStack 2025.1 · Cinder multi-backend RBD · **Mức độ:** cao · **Gặp lần đầu:** 08/2026

## Triệu chứng

Type có tên thương mại và có QoS, nhìn qua tưởng ổn. Cinder trả 202, QoS vẫn ăn đúng. Chỉ phần cứng là sai: **57/57 volume** từng tạo bằng type đó nằm ở pool HDD.

## Nguyên nhân gốc

Không có `volume_backend_name` thì `CapabilitiesFilter` không lọc, `CapacityWeigher` chọn backend nhiều chỗ trống nhất.

Lỗi song sinh cùng đợt: một type khác hứa 5000 IOPS / 400 MB/s nhưng không gắn QoS spec nào, chạy không giới hạn.

## Cách kiểm tra

```bash
openstack volume type list --long -f json | python3 -c "
import json,sys
for t in json.load(sys.stdin):
    if not (t['Properties'] or {}).get('volume_backend_name'): print(t['Name'])"
openstack volume show <volume> -c os-vol-host-attr:host
rbd config image list <pool>/volume-<volume-uuid> | grep qos
```

## Cách sửa

```bash
openstack volume type set --property volume_backend_name=<backend> <type>
```

Chỉ tác động volume tạo mới. Volume cũ muốn dời là migration thật (phải detach).

## Phòng tránh / bài học

- Catalog không chứng minh được gì. Tạo volume thử 1 GB, đọc `os-vol-host-attr:host` và QoS trên image RBD, rồi xoá.
- Đừng suy phần cứng từ tên type.
