# Mất nguồn một node ⇒ Masakari evacuate không qua fence, stonith kẹt `Stopped` không tự hồi

> **Môi trường:** OpenStack 2025.1 · Masakari (hostmonitor + agent multi-probe) · Pacemaker · fence IPMI · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng

Một node một PSU rớt nguồn, BMC chết theo.

- 45 s sau, Masakari evacuate 12 VM (xong trong khoảng 2 phút), **không hề fence**.
- `stonith-<node>` Stopped, failcount INFINITY trên cả 3 control.
- Node đã boot lại, `enabled`, nhưng HA của node đó vẫn liệt.

## Nguyên nhân gốc

- `masakari-hostmonitor` là đường evacuate thứ hai: remote OFFLINE là nó gửi notification, không cần biết node đã bị fence chưa. Lần này an toàn vì node tắt thật. **Nếu chỉ đứt mạng quản trị thì VM chạy hai bản trên cùng một RBD.**
- BMC mất nguồn cùng máy: Pacemaker start `stonith` (tức `fence_ipmilan status`) lần lượt trên 3 control, mỗi lần timeout 20 s là lỗi cứng. Resource không có `failure-timeout` nên không tự hồi khi BMC sống lại.
- Lệnh `pcs resource cleanup <node>` chỉ dọn remote, **không** dọn `stonith-<node>` và `probe-<node>`.

## Cách kiểm tra

```bash
docker exec hacluster_pacemaker pcs status | grep -E "Remote|stonith|FAILED|Stopped"
docker exec hacluster_pacemaker pcs resource debug-monitor probe-compute01 --full | grep score=
```

## Cách sửa

Khi BMC đã trả `status` là ON:

```bash
docker exec hacluster_pacemaker pcs resource cleanup compute01
docker exec hacluster_pacemaker pcs resource cleanup stonith-compute01
docker exec hacluster_pacemaker pcs resource cleanup probe-compute01
```

### Nếu stonith Stopped vì lý do khác (BMC đổi IP, sai mật khẩu)

```bash
docker exec hacluster_pacemaker pcs stonith update stonith-compute01 ip=192.0.2.21
docker exec hacluster_pacemaker pcs stonith cleanup stonith-compute01
```

Nhớ sửa cả biến trong inventory, nếu không chạy lại playbook sẽ ghi đè IP cũ.

## Phòng tránh / bài học

- Quyết định rõ: giữ hay tắt hostmonitor khi agent probe đã là trigger chính.
- Với thiết kế "fence trước, evacuate sau": **PSU đơn = không fence được = không evacuate**. Mất nguồn lại là ca HA xấu nhất. Nên có 2 PSU cắm 2 PDU khác nhau.
- Cảnh báo khi node online mà `stonith`/`probe` không `Started`.
- Evacuate được **không chứng minh** fence hoạt động.
