# Thêm provider bridge, `reconfigure --tags neutron` chạy xanh nhưng không có bridge ⇒ sai tag

> **Môi trường:** OpenStack 2025.1 · Kolla-Ansible 21.x · Ubuntu 24.04 · OVN · **Mức độ:** trung bình · **Gặp lần đầu:** 2026

## Triệu chứng
Đã thêm interface vào `neutron_external_interface` / `neutron_bridge_name` (ví dụ `bond1,bond2` và `br-ex,br-ex2`). Chạy `reconfigure --tags neutron` không lỗi, nhưng dataplane y nguyên: không có `br-ex2`, `ovn-bridge-mappings` không đổi.

## Nguyên nhân gốc
- Tạo bridge và cắm port vật lý nằm ở role `openvswitch` (`post-config.yml`).
- Đặt `ovn-bridge-mappings` nằm ở role `ovn-controller` (`setup-ovs.yml`).

Cả hai role **không** mang tag `neutron`.

## Cách kiểm tra
```bash
docker exec openvswitch_vswitchd ovs-vsctl get Open_vSwitch . external_ids:ovn-bridge-mappings  # mong đợi physnet1:br-ex,physnet2:br-ex2
docker exec openvswitch_vswitchd ovs-vsctl list-ports br-ex2                                     # mong đợi bond2
```

## Cách sửa
Lệnh dưới sẽ enslave NIC vào OVS trên compute. Nếu cụm có Pacemaker/Masakari, **bật maintenance trước**.

```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags openvswitch,ovn-controller
```

Sau đó kiểm tra lại hai lệnh ở trên, và ping các địa chỉ đang nằm trên interface đó (nếu có).

## Phòng tránh / bài học
Đúng tag của service chưa chắc đã đủ. Thành phần phụ thuộc (OVS, ovn-controller) có tag riêng.
