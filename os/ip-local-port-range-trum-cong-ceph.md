# OSD/mon không bind lại được sau restart ⇒ dải cổng ephemeral trùm cổng dịch vụ

> **Môi trường:** Ubuntu 24.04 và CentOS 7 · Ceph · Kolla-Ansible · HCI · **Mức độ:** trung bình · **Gặp lần đầu:** 09/2026

## Triệu chứng
Daemon đang tắt không khởi động lại được vì cổng đã bị một **kết nối đi ra** chiếm. Xác suất thấp mỗi lần restart nhưng tích luỹ, và khi nổ thì rất khó đoán.

## Nguyên nhân gốc
`net.ipv4.ip_local_port_range = 1024 65000` (hoặc `1024 65535`) nuốt trọn mọi cổng dịch vụ. Đo thật trên một node Ceph: **35 kết nối đi ra** đang giữ cổng trong dải OSD 6800–7600.

```
172.16.0.41:6870 -> 172.16.0.44:6808   ceph-osd   <- 6870 là LOCAL port, không phải listener
```

OSD còn quét `ms_bind_port_min..max` tìm cổng khác, nhưng mon `3300`/`6789`, mgr `9283`, `pacemaker_remote` `3121`, node_exporter `9100` là cổng **cố định**.

## Cách kiểm tra
```bash
sysctl net.ipv4.ip_local_port_range net.ipv4.ip_local_reserved_ports
# listener cố định còn nằm trong dải ephemeral mới
ss -lntup | awk 'NR>1{n=split($5,a,":"); p=a[n]; if(p+0>=32768 && p+0<=60999) print p, $7}'
```

## Cách sửa
Đẩy dải ephemeral lên trên cổng dịch vụ:

```conf
net.ipv4.ip_local_port_range = 32768 60999
net.ipv4.ip_local_reserved_ports = 49152-49215   # dải live-migration của libvirt
```

Hẹp dải chưa đủ: cổng cố định nào còn **nằm trong** dải mới (ví dụ WireGuard UDP `51820`) phải thêm vào `ip_local_reserved_ports`.

Áp cả cụm bằng ansible:
```bash
ansible -i /etc/kolla/multinode baremetal -m sysctl -a \
  "name=net.ipv4.ip_local_port_range value='32768 60999' sysctl_file=/etc/sysctl.d/61-openstack-tcp.conf reload=yes"
ansible -i /etc/kolla/multinode baremetal -m sysctl -a \
  "name=net.ipv4.ip_local_reserved_ports value=49152-49215 sysctl_file=/etc/sysctl.d/61-openstack-tcp.conf reload=yes"
ansible -i /etc/kolla/multinode baremetal -m shell -a "sysctl net.ipv4.ip_local_port_range net.ipv4.ip_local_reserved_ports"
```

Đổi lúc đang chạy là an toàn: kết nối đang mở giữ cổng cũ tới khi đóng (đo: 35 → 30 sau vài phút). Không cần restart.

## Phòng tránh / bài học
- Soát playbook chuẩn bị OS: chỗ đặt `1024 65535` sẽ đưa giá trị xấu lên mọi node mới.
- Trên control có HAProxy, khoảng 28 nghìn cổng ephemeral **mỗi cặp (đích, cổng đích)** là đủ, kèm `tcp_tw_reuse=1`.
