# Chạy Ansible chạm vào NIC khi chưa bật maintenance ⇒ Pacemaker fence hàng loạt compute

> **Môi trường:** OpenStack 2025.1 · Kolla-Ansible 21.x · Pacemaker remote + Masakari · HCI · **Mức độ:** cao · **Gặp lần đầu:** 06/2026

## Triệu chứng

Chỉnh ring buffer NIC song song trên 5 node. 3 node bị IPMI reboot, trong lúc Ceph đang chạy, **34 % object degraded**.

## Nguyên nhân gốc

`ethtool -G`, cấu hình lại bond, đổi MTU, restart service mạng đều làm link rớt ngắn. `pacemaker_remote` mất kết nối, Pacemaker gọi `fence_ipmilan` reboot ngay.

## Cách kiểm tra

```bash
docker exec hacluster_pacemaker pcs status | grep -E "Remote|Failed"
```

Phân biệt:

- `Failed Resource Actions`: resource đang lỗi, Pacemaker còn retry. **Có nguy cơ fence tiếp** nếu không cleanup.
- `Failed Fencing Actions`: lịch sử fence đã thất bại. Không tự retry.

## Cách sửa

Quy trình bắt buộc cho mọi playbook chạm network, NIC, bond, sysctl, hoặc restart service trên compute:

```bash
P="docker exec hacluster_pacemaker pcs"
$P node maintenance compute01 compute02
$P status | grep Remote                      # tất cả phải là maintenance

ansible-playbook ...                         # làm việc

$P node unmaintenance compute01 compute02
$P resource cleanup
$P status | grep -E "Remote|Failed"
```

Cleanup là bắt buộc: failcount còn tồn, nếu vượt `migration-threshold` thì node bị fence lại.

Probe bị `Stopped` sau sự cố: `pcs resource restart probe-compute01`.

## Phòng tránh / bài học

- Đừng làm thao tác mạng song song trên mọi node.
- Về thứ tự `cleanup` và `unmaintenance` khi bảo trì có kế hoạch, xem [bài on_maintenance](masakari-on-maintenance-khong-chan-fence.md).
- Cả những thay đổi qua `maintenance-mode` cấp cụm cũng nên giữ cửa sổ ngắn: trong lúc đó node chết thật thì không ai cứu.
