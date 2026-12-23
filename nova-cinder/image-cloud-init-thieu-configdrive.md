# VM luôn `DataSourceNone` dù config-drive đúng ⇒ image thiếu `ConfigDrive` trong `datasource_list`

> **Môi trường:** OpenStack · image cloud-init · **Mức độ:** cao · **Gặp lần đầu:** 2026

## Triệu chứng

VM tạo từ một image cụ thể luôn `cloud-init DataSourceNone`, `no authorized SSH keys`. Export config-drive ra kiểm tra thì đúng label `config-2`, `meta_data.json` và `user_data` đầy đủ.

## Nguyên nhân gốc

`ds-identify` trong image, hàm `dscheck_OpenStack()`: thấy có config-drive thì tự trả `NOT_FOUND` cho datasource `OpenStack`, để `ConfigDrive` xử lý. Nhưng image chỉ khai `datasource_list: [ OpenStack, None ]`, nên không datasource nào khớp. Chính source có `FIXME` cho trường hợp này.

Lỗi độc lập với Neutron/Nova.

## Cách kiểm tra

```bash
# trong image
grep -r datasource_list /etc/cloud/cloud.cfg.d/
cat /run/cloud-init/ds-identify.log
```

## Cách sửa

Trong `/etc/cloud/cloud.cfg.d/90_dpkg.cfg`:

```yaml
datasource_list: [ ConfigDrive, OpenStack, None ]
```

Sửa image đang dùng mà không cần boot:

```bash
openstack image save --file /tmp/img.raw "<image>"
losetup -fP /tmp/img.raw
sgdisk -p /dev/loopX
mount /dev/loopXp1 /mnt
sed -i 's/datasource_list: \[ OpenStack, None \]/datasource_list: [ ConfigDrive, OpenStack, None ]/' \
  /mnt/etc/cloud/cloud.cfg.d/90_dpkg.cfg
umount /mnt; losetup -d /dev/loopX
qemu-img convert -O qcow2 -c /tmp/img.raw /tmp/img.qcow2
openstack image create --file /tmp/img.qcow2 --disk-format qcow2 --container-format bare <ten-moi>
```

### Bẫy kèm theo

Nếu sửa bằng cách tạo volume lớn (ví dụ 25 GB) rồi export, file raw **phình bằng size volume**, image mới đòi `min disk = 25GB` và lỗi `Flavor's disk is too small`. Phải `truncate -s <virtual_size_cu>` rồi `sgdisk -e` để sửa backup GPT header. Verify bằng `qemu-img info`.

## Phòng tránh / bài học

Test mỗi image mới với cả hai đường: metadata qua mạng và config-drive.
