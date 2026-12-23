# Diễn tập fence mà probe không fail hoặc VM không evacuate ⇒ giả lập lỗi sai cách

> **Môi trường:** Kolla 2025.1 · Ceph msgr2 · Masakari + Pacemaker · **Mức độ:** trung bình · **Gặp lần đầu:** 05/2026

## Triệu chứng

- `docker stop nova_libvirt` nhưng vài giây sau container chạy lại.
- Chặn port 6789 mà probe `rbd` vẫn PASS.
- Fence xong node boot lại, không có evacuate.

## Nguyên nhân gốc

- Kolla quản container bằng systemd unit, nó khởi động lại.
- Ceph dùng msgr2 port **3300** làm mặc định. Client chỉ cần một trong hai cổng.
- `fence_action=reboot`: node boot xong trước khi Masakari thấy OFFLINE.

## Cách sửa (chỉ làm trên node đã dời hết VM thật, hoặc có cửa sổ bảo trì)

```bash
# trên node mục tiêu
systemctl stop kolla-nova_libvirt-container.service
iptables -I OUTPUT -p tcp --dport 6789 -j DROP
iptables -I OUTPUT -p tcp --dport 3300 -j DROP
iptables -I INPUT  -p tcp --dport 3121 -j DROP
```

Trong lúc diễn tập, dùng `off` thay cho `reboot`:

```bash
pcs resource update probe-compute01 fence_action=off enable_fence=true
# sau khi evacuate xong: bật node, rồi trả lại
pcs resource update probe-compute01 fence_action=reboot
pcs resource cleanup compute01
```

Tương tự, muốn giữ `pacemaker_remote` tắt thì dùng `systemctl stop kolla-hacluster_pacemaker_remote-container.service`, không dùng `docker stop`.

## Phòng tránh / bài học

- Khi tự động không chạy, **đừng vội `nova evacuate` tay** trong lúc Pacemaker đang fence: hai host cùng ghi một RBD là hỏng volume. Xác nhận node đã tắt trước.
- Kết quả đo tham khảo: từ lúc gây lỗi tới VM ACTIVE ở node khác khoảng 90 s (1 VM test).
