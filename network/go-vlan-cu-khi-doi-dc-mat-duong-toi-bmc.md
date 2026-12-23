# Dời DC gỡ "VLAN cũ không dùng nữa" ⇒ mất đường tới BMC, fence chết, HA liệt âm thầm

> **Môi trường:** OpenStack HA VM · Pacemaker (`fence_ipmilan`) · Masakari · Ubuntu 24.04 netplan · **Mức độ:** cao · **Gặp lần đầu:** 09/2026

## Triệu chứng
Sau khi chuyển DC, control không tới được dải BMC. Không có lỗi nào ở OpenStack cho tới khi cần fence.

## Nguyên nhân gốc
Runbook di dời **giả định** DC mới chỉ cấp 2 VLAN nên mọi thứ trên bond quản trị phụ (ở đây `bond2`) sẽ biến mất. Thực tế DC mới vẫn trunk VLAN 101, và `bond2.101` là đường **duy nhất** tới BMC. Gỡ nó đi:

| Mất gì | Kéo theo |
|---|---|
| Route tới dải BMC | `fence_ipmilan` không tới được BMC |
| Fence không chạy | Masakari không evacuate, HA liệt âm thầm |

## Cách kiểm tra
Trước khi đụng vào bond/VLAN, xem BMC đang đi đường nào:

```bash
ip route get 192.0.2.10
# phải ra: via <gateway VLAN 101> dev bond2.101
```

## Cách sửa
Khôi phục VLAN interface trong netplan của cả 3 control, rồi kiểm tra lại route và `ipmitool -I lanplus -H <bmc_ip> ... chassis power status`.

## Phòng tránh / bài học
- Đừng suy VLAN nào "không còn" từ kế hoạch. Đo trên switch và trên node.
- Comment trong file cấu hình (keepalived, netplan) ghi "VLAN đã gỡ" trong khi thân file vẫn định nghĩa nó là chuyện có thật. Tin `ip link`, đừng tin comment.
- Sau khi chuyển DC, kiểm fence như một hạng mục riêng.
- Khi có thêm tunnel/route mới, kiểm longest-prefix để chắc dải BMC không bị route sang đường khác.
