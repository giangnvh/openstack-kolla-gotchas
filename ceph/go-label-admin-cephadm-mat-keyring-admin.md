# Gỡ label `_admin` của cephadm ⇒ keyring admin trên host bị XOÁ ⇒ probe HA fail, suýt fence node

> **Môi trường:** Ceph Squid 19.2 (cephadm) · HCI · Pacemaker multi-probe · **Mức độ:** cao · **Gặp lần đầu:** 12/2026

## Triệu chứng

Sau `ceph orch host label rm compute01 _admin`, agent HA chạy `rbd ls vms` trên compute01 bắt đầu fail. Điểm fence đứng ở **3/5** suốt 35 phút. Thêm một probe hỏng nữa là node bị power-off.

## Nguyên nhân gốc

Gỡ label `_admin` làm cephadm **xoá** `/etc/ceph/ceph.client.admin.keyring` trên host đó. Mọi thứ đang dùng ké keyring này (probe HA, script, cron) sẽ hỏng.

Các node mà keyring được chép tay thì cephadm không quản, nên không bị.

## Cách kiểm tra

```bash
ceph orch host ls                      # node nào đang có label _admin
ssh compute01 ls /etc/ceph/
ssh compute01 rbd ls vms
```

Trước khi gỡ label, tìm xem trên host đó có gì đọc keyring admin (nhất là log `rbd:` của agent health-check).

## Cách sửa

```bash
ceph orch host label add compute01 _admin
```

## Phòng tránh / bài học

- Probe HA nên dùng keyring riêng, quyền tối thiểu, không phụ thuộc label `_admin`.
- Trước khi dời vai trò Ceph, liệt kê những thứ phụ thuộc ngầm vào file cephadm quản lý.
- Liên quan: [dời IP mon Ceph trong OpenStack](doi-ip-mon-ceph-trong-openstack.md).
