# `default_volume_type` đặt sai file trong Kolla ⇒ bị bỏ qua im lặng, volume rơi xuống HDD

> **Môi trường:** OpenStack 2025.1 · Kolla-Ansible 21.x · Cinder multi-backend RBD · **Mức độ:** cao · **Gặp lần đầu:** 2026

## Triệu chứng

`cinder.conf` "đã có" `default_volume_type`, nhưng API trả `__DEFAULT__`. Volume tạo không chỉ định `--type` rơi xuống HDD, không QoS.

## Nguyên nhân gốc

Option do **cinder-API** đọc. Kolla chỉ merge đúng 4 nguồn:

```
/etc/kolla/config/global.conf
/etc/kolla/config/cinder.conf                    ← mọi container cinder
/etc/kolla/config/cinder/<container>.conf        ← chỉ container đó
/etc/kolla/config/cinder/<hostname>/cinder.conf
```

- Đặt trong `cinder/cinder-volume.conf`: chỉ tới `cinder_volume`.
- Đặt trong `cinder/cinder.conf`: **không nằm trong danh sách**, bỏ qua không warning.
- File trong thư mục con kiểu `cinder/cinder-backup/cinder-backup.conf` cũng bị bỏ qua.

`__DEFAULT__` không có `volume_backend_name`, nên scheduler chọn backend còn nhiều chỗ nhất (ở cụm chúng tôi là HDD).

## Cách kiểm tra

Hỏi API, đừng chỉ `grep` trong container:

```bash
TOK=$(openstack token issue -f value -c id); PROJ=$(openstack token issue -f value -c project_id)
curl -s -H "X-Auth-Token: $TOK" http://10.0.0.10:8776/v3/$PROJ/types/default
```

## Cách sửa

Chuyển option vào `/etc/kolla/config/cinder.conf`:

```ini
[DEFAULT]
default_volume_type = <type>
```

```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags cinder
openstack volume type set --private __DEFAULT__    # __DEFAULT__ không xoá được
```

Tạo/attach volume fail vài chục giây lúc reconfigure; VM đang chạy không ảnh hưởng.

Volume cũ: `openstack volume set --type <type> --retype-policy never <volume>` (volume phải `available`; RBD không migrate volume `in-use`).

## Phòng tránh / bài học

Với mọi option custom: kiểm nó đã vào **đúng container** đọc nó.
