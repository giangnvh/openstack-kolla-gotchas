# Bật SBD watchdog trên hacluster của Kolla ⇒ cả 8 node bị softdog reboot

> **Môi trường:** Kolla-Ansible · Pacemaker trong container · 3 control + 5 compute remote · **Mức độ:** cao · **Gặp lần đầu:** 05/2026

## Triệu chứng

Năm lần outage trong một ngày: cluster restart loop, rồi softdog reboot toàn bộ 8 node, rồi `stonith-watchdog-timeout configured but SBD not active`.

## Nguyên nhân gốc

- `SBD_SYNC_RESOURCE_STARTUP=yes` làm SBD không kịp "đá" watchdog trong lúc khởi động.
- `stonith-watchdog-timeout` là thuộc tính **toàn cụm**: mọi member (cả control lẫn compute) phải chạy SBD. Chỉ cài trên compute là hỏng.
- Giá trị đã ghi vào CIB thì đồng bộ khắp cụm; sửa tay `cib.xml` không đủ.
- Kolla xoá và tạo lại container, rất dễ kích watchdog.

## Cách kiểm tra

```bash
docker exec hacluster_pacemaker pcs property config | grep -E "have-watchdog|stonith-watchdog-timeout"
```

## Cách sửa

Chúng tôi gỡ hẳn SBD, chỉ giữ fence IPMI. Phải xoá CIB và bootstrap lại (hoặc tăng `admin_epoch` và xoá file history).

## Phòng tránh / bài học

- Một lớp fence IPMI đủ cho phần lớn tình huống. Lớp watchdog dễ gây thiệt hại hơn sự cố nó phòng.
- Nếu vẫn muốn: chạy SBD ổn định trên **mọi** member trước, đặt `stonith-watchdog-timeout` sau cùng, thử trên một node, có sẵn rollback.
