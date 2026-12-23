# BMC báo `Default Gateway MAC` toàn số 0 ⇒ không có nghĩa là BMC mất mạng

> **Môi trường:** máy chủ Supermicro X10DRi · IPMI · **Mức độ:** thấp · **Gặp lần đầu:** 09/2026

## Triệu chứng
`ipmitool lan print 1` cho `Default Gateway MAC: 00:00:00:00:00:00`, dễ kết luận "BMC chưa có L2".

## Nguyên nhân gốc
Firmware không điền field này. Nó **luôn** bằng 0, kể cả khi BMC thông hoàn toàn và `ipmitool -I lanplus` từ xa chạy tốt. Vấn đề thật trong lần đó chỉ là cấu hình sai gateway.

## Cách kiểm tra
```bash
ping -c2 <bmc_ip>
ipmitool -I lanplus -H <bmc_ip> -U <user> -P "$PASS" chassis power status
```

## Cách sửa
Sửa IP/gateway cho đúng. Nếu đã đổi cấu hình mà BMC không chịu nhận:
```bash
ipmitool mc reset cold     # chờ khoảng 75 giây
```

## Phòng tránh / bài học
Chẩn đoán BMC bằng phép thử chức năng (`ping`, `chassis power status`), không bằng field hiển thị.
