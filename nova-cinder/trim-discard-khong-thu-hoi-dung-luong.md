# Chạy `fstrim` mà Ceph không giảm dung lượng ⇒ virtio-blk nuốt TRIM, và số Ceph vốn lớn hơn `df`

> **Môi trường:** OpenStack 2025.1 · Nova/Cinder trên Ceph RBD · **Mức độ:** trung bình · **Gặp lần đầu:** 2026

## Triệu chứng

Guest xoá dữ liệu, pool không giảm. Hoặc đã trim mà `rbd du` vẫn cao hơn `df` trong máy nhiều.

## Nguyên nhân gốc

**TRIM cần đủ 4 lớp:**

| Lớp | Cấu hình |
|---|---|
| Hypervisor | `[libvirt] hw_disk_discard = unmap` |
| Disk bus | **virtio-scsi** (image `hw_disk_bus=scsi`, `hw_scsi_model=virtio-scsi`) |
| Cinder | `report_discard_supported = True` |
| Guest | chạy `fstrim` hoặc mount `-o discard` |

Chúng tôi thấy virtio-blk trong cấu hình này bỏ TRIM im lặng. Chỉ VM tạo mới sau khi cấu hình mới nhận bus mới.

**Số Ceph luôn lớn hơn `df`:** `rbd du` đếm theo nguyên object 4 MiB; object còn 4 KiB cũng tính đủ. Ca đo: `df` 18,4 GiB, Ceph đếm 29,3 GiB, lấy mẫu block thật khoảng 20 GiB. Phần chênh là cấu trúc, TRIM không san được.

## Cách kiểm tra

```bash
# trong guest: DISC-MAX phải > 0
lsblk -o NAME,DISC-GRAN,DISC-MAX
# trên compute
docker exec nova_libvirt virsh guestinfo <domain> --filesystem
# dung lượng Ceph theo object
rbd diff --whole-object <pool>/<image> --format json \
  | python3 -c 'import json,sys;print(sum(e["length"] for e in json.load(sys.stdin) if str(e["exists"]).lower()=="true")/2**30)'
```

## Cách sửa

```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags nova,cinder
openstack image set --property hw_disk_bus=scsi --property hw_scsi_model=virtio-scsi \
  --property hw_disk_discard=unmap --property hw_qemu_guest_agent=yes <image>
# trim từ host, cần qemu-guest-agent trong guest
docker exec nova_libvirt virsh domfstrim <domain>
```

VM cũ: rebuild, detach/attach volume, hoặc `rbd sparsify` khi VM tắt.

## Phòng tránh / bài học

- Đừng hứa với khách "chạy fstrim là khớp". Muốn đối chiếu thì lấy số từ guest agent.
- Volume có snapshot backup thì TRIM không trả chỗ: xem [snapshot ghim dung lượng](snapshot-backup-ghim-dung-luong.md).
- Volume có QoS: xem [discard bị QoS throttle](swap-volume-treo-ca-vm-do-qos-discard.md).
- Cron chạy trim phải có giám sát; một cron của chúng tôi từng hỏng `rc=127` mỗi đêm nhiều tháng không ai biết.
