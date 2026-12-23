# Mọi VM boot từ volume fail `invalid secret uuid` ⇒ comment cùng dòng bị oslo.config đọc làm giá trị

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · Cinder/Ceph RBD · **Mức độ:** cao · **Gặp lần đầu:** 2026

## Triệu chứng
Instance boot từ Cinder volume đều fail `MaxRetriesExceeded` sau khi thử hết compute. Log libvirt: `libvirt.libvirtError: XML error: invalid secret uuid`.

## Nguyên nhân gốc
oslo.config **không coi `#` sau value là comment**.

```ini
# SAI: cả phần comment nằm trong giá trị
rbd_secret_uuid = <secret-uuid>   # = cinder_rbd_secret_uuid trong passwords.yml
```

Cinder truyền chuỗi UUID kèm comment vào domain XML.

## Cách kiểm tra
```bash
grep -rnE '^[a-z_]+ *=.*[[:space:]]#' /etc/kolla/config/
```

## Cách sửa
Comment đặt ở **dòng riêng**, rồi reconfigure:

```ini
# = cinder_rbd_secret_uuid trong passwords.yml
rbd_secret_uuid = <secret-uuid>
```
```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags cinder,nova
```

## Phòng tránh / bài học
Mọi giá trị trong file `.conf` custom phải thuần. Áp cho mọi service dùng oslo.config, không riêng Cinder.
