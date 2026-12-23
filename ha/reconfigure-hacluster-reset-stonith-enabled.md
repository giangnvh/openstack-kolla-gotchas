# `reconfigure --tags hacluster` đặt lại `stonith-enabled=false` ⇒ fence chạy mà VM không được evacuate

> **Môi trường:** OpenStack 2025.1 · Kolla-Ansible 21.x · Masakari + Pacemaker · **Mức độ:** cao · **Gặp lần đầu:** 06/2026

## Triệu chứng

Node chết, fence power-off thật (IPMI báo OFF), nhưng Pacemaker vẫn giữ node `RemoteOnline`, probe `FAILED (blocked)`. Masakari không evacuate. HA liệt im lặng.

## Nguyên nhân gốc

Mỗi lần `reconfigure --tags hacluster` (hoặc redeploy image hacluster), Kolla đặt lại `stonith-enabled=false`.

Với giá trị này, fencer vẫn tắt nguồn được, nhưng policy engine không dùng kết quả để đánh dấu node OFFLINE. Masakari đọc trạng thái node từ Pacemaker nên không biết.

## Cách kiểm tra

```bash
docker exec hacluster_pacemaker pcs property config | grep -iE "stonith-enabled|no-quorum"
# phải là: stonith-enabled=true, no-quorum-policy=stop
```

## Cách sửa

```bash
docker exec hacluster_pacemaker pcs property set stonith-enabled=true
docker exec hacluster_pacemaker pcs property set no-quorum-policy=stop
```

Nên gói thành một playbook "post-kolla-hacluster" và chạy **sau mỗi lần** reconfigure/deploy hacluster, kể cả `deploy --limit`.

Ca thực tế: diễn tập evacuate fail nhiều vòng; đặt `true` xong, Masakari evacuate 34 VM ngay.

## Phòng tránh / bài học

- Đặt alert khi `stonith-enabled=false`.
- Liên quan: [reconfigure làm remote flap](reconfigure-hacluster-lam-remote-flap.md).
