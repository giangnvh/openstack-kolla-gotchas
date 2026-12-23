# Đặt `path_mtu` mà VM vẫn MTU 1442 ⇒ Neutron lấy `min()`, và `neutron/neutron.conf` là file chết

> **Môi trường:** OpenStack 2025.1 · Kolla-Ansible 21.x · OVN/Geneve · bond MTU 9000 · **Mức độ:** trung bình · **Gặp lần đầu:** 09/2026

## Triệu chứng
- Đã nâng MTU underlay, đặt `path_mtu = 1558`, reconfigure sạch, giá trị vào đủ 3 container neutron-server. Network Geneve **mới tạo vẫn 1442**.
- Một option đặt trong `/etc/kolla/config/neutron/neutron.conf` không bao giờ có tác dụng.

## Nguyên nhân gốc
**1. Kolla không merge `<config>/neutron/neutron.conf`.** Danh sách merge (xem `roles/neutron/tasks/config.yml`): template `neutron.conf.j2` + `<config>/neutron.conf` (top-level) + `<config>/neutron/<hostname>/neutron.conf`. File đặt sai bị bỏ qua **im lặng**.

**2. `path_mtu` bị `min()` với `global_physnet_mtu`** (mặc định 1500):

```python
# ML2TunnelTypeDriver.get_mtu
seg_mtu = super().get_mtu()                  # = global_physnet_mtu
if cfg.CONF.ml2.path_mtu > 0: mtu.append(cfg.CONF.ml2.path_mtu)
return min(mtu) - ip_header_length           # -20; geneve trừ thêm max_encap_size 38
# VlanTypeDriver / FlatTypeDriver.get_mtu
return min(global_physnet_mtu, physical_network_mtus[physnet])
```

`min(1500, 1558) − 20 − 38 = 1442`.

## Cách kiểm tra
```bash
openstack network show <network> -c mtu
docker exec neutron_server grep -rE 'global_physnet_mtu|path_mtu|physical_network_mtus' /etc/neutron/
```

## Cách sửa
Muốn VM tenant đạt 1500 phải đặt **cả ba**:

```ini
# /etc/kolla/config/neutron.conf          (TOP-LEVEL)
[DEFAULT]
global_physnet_mtu = 1558
```
```ini
# /etc/kolla/config/neutron/ml2_conf.ini
[ml2]
path_mtu = 1558
physical_network_mtus = physnet1:1500,physnet2:1500
```
```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags neutron
```

`physical_network_mtus` giữ provider network ở 1500. Thiếu nó, provider network mới sẽ nhảy lên 1558 trên đường thật 1500 và mất gói im lặng.

Kết quả đo: network Geneve mới = 1500, VLAN provider mới = 1500.

## Phòng tránh / bài học
- Network **đã tạo** giữ MTU cũ trong DB: phải `openstack network set --mtu 1500 <network>` từng cái, rồi VM renew DHCP.
- Neutron không kiểm tra NIC thật có đúng như khai báo không. MTU trên NIC/bond là việc của netplan.
- Sau khi đổi config, xác nhận bằng cách tạo network thử rồi xoá.
