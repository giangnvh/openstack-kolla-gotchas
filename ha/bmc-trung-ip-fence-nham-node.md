# BMC máy mới trùng IP với BMC đang chạy ⇒ fence có thể tắt nhầm node (kể cả control)

> **Môi trường:** IPMI · fence_ipmilan · Pacemaker · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng

Không có triệu chứng rõ. IPMI vẫn trả lời, nhưng là trả lời của máy khác. Gặp 3 lần, trong đó có lần trùng BMC của control01, có lần trùng đúng đích `stonith` đang dùng.

## Nguyên nhân gốc

Máy về đã đặt sẵn IP BMC tĩnh. Hai thiết bị cùng IP, ARP đổi là `fence_ipmilan` đánh vào máy khác hoặc hụt.

## Cách kiểm tra

So GUID in-band (chạy trên máy mới) với GUID qua mạng của IP được giao:

```bash
ipmitool mc guid                                                  # trên máy mới
ipmitool -I lanplus -H 192.0.2.30 -U <user> -E mc guid            # từ control
```

So in-band với **mọi** BMC đang dùng, kể cả control và node sắp bỏ. Mật khẩu đưa qua biến `IPMI_PASSWORD` (`-E`), không gõ trên dòng lệnh.

## Cách sửa

Đổi IP in-band trên máy mới, rồi kiểm lại GUID:

```bash
ipmitool lan set 1 ipaddr 192.0.2.31
ipmitool lan print 1
```

## Phòng tránh / bài học

- Đưa phép so GUID vào tiền kiểm, **trước** khi tạo resource stonith.
- Không cấp lại IP BMC của node cũ khi node đó chưa tắt hẳn.
- Ping đầu tiên tới BMC qua gateway có thể rớt do ARP lạnh; thử lại trước khi kết luận.
