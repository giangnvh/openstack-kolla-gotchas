# Retype volume đang gắn (swap_volume) làm cả VM đứng 70–104 giây ⇒ QoS librbd tính discard theo byte

> **Môi trường:** OpenStack 2025.1 · Ceph Squid 19.2.3 (librbd) · QEMU 8.2 (Ubuntu noble) · libvirt 10 · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng

`openstack volume set --type <type> --retype-policy on-demand` trên volume đang gắn:

- Máy khách **đứng hoàn toàn** 70–104 s (không chỉ I/O).
- `VolumeRebaseFailed: … cannot acquire state change lock (held by monitor=remoteDispatchConnectGetAllDomainStats)`.
- Cinder hoàn tác nhưng block job mirror vẫn chạy vào image tạm đã mất bản ghi.

Trông như lỗi của libvirt exporter, nhưng gọi tay `virsh domstats --block` cũng treo y hệt.

## Nguyên nhân gốc

Ba lớp chồng nhau, đã tái hiện riêng từng lớp:

1. QoS `back-end` chạy trong librbd của QEMU. librbd tính `discard`/`write_same` **theo độ dài** vào ngân sách bps, chung hàng đợi với đọc/ghi.
2. QEMU mirror ghi 0 toàn bộ ổ đích trước khi chép. 20 GiB ÷ 200 MB/s ≈ **95 s đứng ở 0 %**.
3. QEMU 8.2 `qemu_rbd_get_specific_info` chạy `rbd_read` **đồng bộ, giữ BQL** ở mỗi `query-named-block-nodes` (nằm trong `GetAllDomainStats --block`). Lệnh đọc xếp sau 95 s zeroing, main loop và vCPU đứng theo. Upstream sửa ở commit `4af976ef`, từ QEMU 10.1.

Cùng gốc 1: `fstrim` trên volume có QoS làm I/O của chính VM phải chờ (discard 4 GiB ⇒ đọc 4 KiB chờ 21 s).

## Cách kiểm tra

```bash
rbd config image list <pool>/volume-<volume-uuid> | grep qos
rbd config pool get <pool> rbd_qos_exclude_ops
docker exec nova_libvirt dpkg-query -W qemu-system-common
```

## Cách sửa

```bash
rbd config pool set <pool> rbd_qos_exclude_ops discard,write_same
```

Image **đang mở** không tự nhận cấu hình pool; phải mở lại hoặc refresh cấu hình image.

Sau sửa: retype 20 GiB xong 132 s, query chậm nhất 0,61 s, máy khách không treo. Rollback: `rbd config pool rm <pool> rbd_qos_exclude_ops`.

Dọn sau một lần swap hỏng:

```bash
virsh blockjob <instance-uuid> sda --abort
rbd rm <pool>/<image-tam>      # CHỈ khi Cinder không còn bản ghi và rbd status không còn watcher
```

## Phòng tránh / bài học

- Lớp 3 vẫn còn cho tới khi QEMU được vá: RBD chậm vì bất kỳ lý do gì thì scrape libvirt có thể làm **cả VM** đứng.
- QEMU 8.x còn [LP #2156307](https://bugs.launchpad.net/bugs/2156307): `blockdev-mirror` có thể mất ghi im lặng lúc khởi động job. Cân nhắc chép offline cho ổ quan trọng tới khi có bản vá.
- Nếu tự chép image bằng `rbd cp` (đi vòng Cinder): `conf_rbd_qos_*` của type cũ được chép theo, phải tự ghi lại QoS của type mới.
