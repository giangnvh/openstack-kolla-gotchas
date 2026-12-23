# BMC để Power Restore `always-off` ⇒ mất điện hoặc power cycle xong máy không tự bật

> **Môi trường:** BMC Supermicro · fence IPMI · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng

Sau mất điện tủ rack, node nằm tắt cho tới khi có người bật tay. HA evacuate được nhưng node không quay lại cụm.

## Nguyên nhân gốc

Máy mới về thường để `always-off`.

## Cách kiểm tra

```bash
read -rs IPMI_PASSWORD; export IPMI_PASSWORD     # không gõ mật khẩu trên dòng lệnh
ipmitool -I lanplus -H 192.0.2.21 -U <user> -E chassis status | grep "Power Restore"
```

`chassis policy list` chỉ liệt kê policy BMC **hỗ trợ**, không phải policy đang đặt.

## Cách sửa

```bash
ipmitool -I lanplus -H 192.0.2.21 -U <user> -E chassis policy previous
```

Đổi policy không khởi động lại máy. Đối chiếu IP với resource `stonith-<node>` trước khi đổi.

## Phòng tránh / bài học

- Đặt policy ngay lúc join, quét cả cụm định kỳ (lấy danh sách IP từ các resource stonith trong CIB).
- Control node cũng cần kiểm: nếu để `always-off` có chủ đích thì runbook mất điện phải ghi bước bật tay.
