# Floating IP / provider network không tới được ⇒ kernel VLAN sub-interface trùng provider VLAN

> **Môi trường:** OpenStack 2025.1 · Kolla-Ansible 21.x · Ubuntu 24.04 · OVN/OVS · **Mức độ:** cao · **Gặp lần đầu:** 2026

## Triệu chứng
Floating IP hoặc provider network không thông trên compute, dù cấu hình Neutron/OVN nhìn đúng.

## Nguyên nhân gốc
Interface dùng làm `neutron_external_interface` (ví dụ `bond1`) lại có thêm VLAN sub-interface của kernel (ví dụ `bond1.340`) **trùng VLAN ID với provider VLAN**. Kernel `vlan_do_receive()` nhận gói trước `rx_handler` của OVS, nên OVS không bao giờ thấy gói đó.

## Cách kiểm tra
```bash
ip -d link show type vlan          # VLAN kernel nào đang nằm trên bond của provider
docker exec openvswitch_vswitchd ovs-vsctl list-ports br-ex
```

## Cách sửa
- Gỡ VLAN sub-interface trùng provider VLAN khỏi netplan của compute. Compute không cần IP WAN.
- Quản trị compute qua VPN hoặc jump host là control.
- Nếu compute đang đi Internet qua chính sub-interface đó: chạy `apt upgrade` **trước** khi gỡ. Gỡ xong là mất default route ra Internet (trừ khi có HTTP proxy hoặc NAT qua control).

## Phòng tránh / bài học
- Áp dụng cho **mọi** provider interface, kể cả interface thứ hai (`physnet2`/`br-ex2`), ví dụ không tạo `bond2.103` nếu VLAN 103 là provider VLAN.
- Sub-interface khác VLAN (ví dụ `bond2.101` cho mạng backup/quản trị) thì giữ được. Khi đó **không** cấp provider network VLAN 101 trên `physnet2`, nếu không mạng đó sẽ chết.
