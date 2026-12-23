# Fence = reboot mà node kẹt OFF / bị fence lặp ⇒ BMC ít phiên IPMI và hai đường fence chồng nhau

> **Môi trường:** Pacemaker remote · agent OCF multi-probe tự viết · BMC đời Supermicro X10 · fence_ipmilan · **Mức độ:** cao · **Gặp lần đầu:** 06/2026

## Triệu chứng

- `fence reboot` timeout 120 s, node kẹt **OFF**, phải bật tay.
- Node đang cold boot lại bị Pacemaker fence tiếp; cluster nghẽn, hostmonitor treo khoảng 5 phút.
- Node boot xong và kết nối lại trước khi Masakari kịp phát hiện, nên **không** evacuate.

## Nguyên nhân gốc

1. BMC X10 chỉ chịu khoảng 2–4 phiên IPMI. Probe tự viết mở phiên IPMI mỗi 60 s, tranh với fence. Đo: reboot riêng lẻ chỉ 55 s (OFF 29 s + ON 26 s), có tranh phiên thì hơn 120 s.
2. Remote resource mặc định tự fence khi mất kết nối port 3121, song song với fence của probe.
3. Với `reboot`, có race giữa thời gian node boot lại và thời gian Masakari phát hiện OFFLINE.

## Cách sửa

| Tham số | Giá trị | Lý do |
|---|---|---|
| Probe BMC định kỳ | tắt | Không tính vào điểm fence mà chiếm phiên IPMI |
| remote `reconnect_interval` | 60 | Retry thay vì leo thang fence |
| remote `op monitor on-fail` | `block` | Chỉ một bên được quyền fence |
| stonith `pcmk_off_timeout` | 90 | Đủ dư cho BMC chậm |

Tách reboot thành **OFF → thông báo Masakari → ON**:

```
score đạt ngưỡng → pcs stonith fence <node> --off
                 → POST /v1/notifications (COMPUTE_HOST) lên masakari-api
                 → fence_ipmilan -o on (retry 4 lần)
```

Gọi `pcs stonith fence`, **đừng** gọi thẳng `fence_ipmilan`: gọi thẳng thì CIB không cập nhật, Masakari không thấy node OFFLINE.

Đo sau khi sửa (node 44 VM): OFFLINE sau 100 s, gửi notification sau 103 s, 44/44 VM ACTIVE sau khoảng 7 phút.

## Phòng tránh / bài học

- Đừng `on-fail=fence` trên resource probe chạy ở control: nó sẽ fence **control**, không phải compute.
- Script OCF chạy nền thì `ocf_log` không tới được log Pacemaker. Ghi thêm ra file riêng.
- Đổi đời BMC thì đo lại trước khi nới các tham số trên.
