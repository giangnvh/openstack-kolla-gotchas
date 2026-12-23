# Đặt Masakari `on_maintenance` rồi vá OS ⇒ node vẫn bị fence power-off

> **Môi trường:** OpenStack 2025.1 · Masakari · Pacemaker remote · agent multi-probe tự gọi fence · **Mức độ:** cao · **Gặp lần đầu:** 07/2026

## Triệu chứng

Host đã `on_maintenance=true`, chạy `apt upgrade`, node vẫn bị tắt nguồn. Log lại có `masakari 409 (host đã under maintenance)`, trông như maintenance đang hoạt động.

```
Node compute01 state is now lost | source=remote_node_down
Client stonith_admin.NNN wants to fence (off) compute01 using any device
Operation 'off' targeting compute01 by control03 for stonith_admin.NNN@control01: OK
multi-probe-remote(probe-compute01): masakari 409 (host đã under maintenance), OK
```

## Nguyên nhân gốc

Có **ba** cơ chế cùng tên "maintenance", chỉ một cái chặn fence.

| Tầng | Lệnh | Chặn được | KHÔNG chặn |
|---|---|---|---|
| Pacemaker node maintenance | `pcs node maintenance <node>` | **fence** | scheduler xếp VM mới |
| Masakari `on_maintenance` | `openstack segment host update --on_maintenance true` | evacuate | **fence** |
| Disable nova-compute | `openstack compute service set --disable` | VM mới | fence, evacuate |

Client là `stonith_admin` chứ không phải `pacemaker-controld`: fence do agent probe chủ động gọi.

## Cách kiểm tra

```bash
docker exec hacluster_pacemaker pcs status nodes | grep -A1 Maintenance
openstack segment host list <segment>
openstack compute service list --service nova-compute
```

## Cách sửa (quy trình bảo trì một node, đúng thứ tự)

```bash
D="docker exec hacluster_pacemaker"
$D pcs node maintenance compute01                                        # 1. chặn fence (hay bị quên)
openstack segment host update --on_maintenance true <segment> compute01  # 2. không evacuate
openstack compute service set compute01 nova-compute --disable           # 3. không nhận VM mới

# ... bảo trì ...

openstack compute service set compute01 nova-compute --enable
openstack segment host update --on_maintenance false <segment> compute01
$D pcs resource cleanup compute01        # cleanup khi node còn unmanaged
$D pcs node unmaintenance compute01      # gỡ chặn fence sau cùng
```

`pcs node maintenance <node>` là đủ cho một node: nó unmanage cả `probe-<node>` dù resource này chạy trên control khác.

Thứ tự `cleanup` rồi `unmaintenance`: nếu unmaintenance trước, scheduler tính lại ngay với failcount cũ và có thể fence. Đây là suy luận từ hành vi scheduler, **chúng tôi chưa drill để xác nhận**.

## Phòng tránh / bài học

- Đóng gói 3 bước vào một script hoặc nút bấm, đừng nhớ bằng đầu.
- Chiều ngược lại cũng cần nhớ: host để quên `on_maintenance=True` thì Masakari **âm thầm không evacuate**. Gỡ bằng `openstack segment host update <segment> <host> --on_maintenance False`, và kiểm định kỳ.
