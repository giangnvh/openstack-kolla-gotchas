# Mọi VM trên một network đều `DataSourceNone` ⇒ network thiếu port metadata của OVN

> **Môi trường:** OpenStack 2025.1 · OVN · **Mức độ:** cao · **Gặp lần đầu:** 2026

## Triệu chứng
- VM tạo trên **một network cụ thể** không nhận metadata. Console log: `No active metadata service found`, rồi `Datasource DataSourceNone`.
- VM có IP, có route tới `169.254.169.254`.
- Đã thử đủ 4 tổ hợp (port fixed IP / port DHCP, có / không `--use-config-drive`), đều fail như nhau, nên loại được nguyên nhân do port hay config-drive.

## Nguyên nhân gốc
Mỗi network cần đúng một port ẩn `device_owner=network:distributed` (`device_id=ovnmeta-<network_id>`). OVN dựa vào port này để dựng namespace và haproxy proxy metadata trên từng compute. Network lỗi **thiếu hẳn port đó** trong Neutron DB. Một khả năng là bị xoá tay nhầm, vì trông nó giống port "lạ" không rõ chủ.

Dấu hiệu trong log `neutron-ovn-metadata-agent`: có dòng `Port ... bound to our chassis` nhưng **không** có `Provisioning metadata for network ...` theo sau. Network bình thường luôn có đủ cặp.

## Cách kiểm tra
```bash
openstack port list --network <network-id> --device-owner network:distributed -f value -c ID -c "Fixed IP Addresses"
# rỗng = thiếu port metadata
```

## Cách sửa
Tạo lại port. Neutron tự sync sang OVN NB thành `Logical_Switch_Port type=localport`.

```bash
openstack port create \
  --network <network-id> \
  --device-owner network:distributed \
  --device ovnmeta-<network-id> \
  --fixed-ip subnet=<subnet-id> \
  --disable-port-security \
  ovnmeta-<ten-network>
```

## Phòng tránh / bài học
- Port này chiếm vĩnh viễn **1 IP mỗi network** (không phải mỗi VM). Nếu network là dải public gắn thẳng, đó là một IP public thật và không cấp lại được.
- IP đó không cần "online" trên mạng thật: traffic metadata bị OVN chặn ngay tại flow trên compute. Nhưng **đừng** cấu hình IP đó cho thiết bị thật ngoài OpenStack, sẽ xung đột IP ở tầng vật lý.
- Đừng dọn port `network:distributed` khi thấy "không rõ chủ".
