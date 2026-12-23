# Remote node thiếu `reconnect_interval` ⇒ fence xong node boot lại mà không tự vào cluster

> **Môi trường:** Pacemaker remote trong container Kolla · fence = reboot (HCI) · **Mức độ:** cao · **Gặp lần đầu:** 09/2026

## Triệu chứng

Node reboot và lên bình thường, nhưng `pcs status` vẫn `RemoteOFFLINE`, resource kẹt `Stopped`:

```
Failed Resource Actions:
  * compute05 start on control01 could not be executed
    (Timed Out: No route to host without enough time to retry)
```

## Nguyên nhân gốc

Cold boot mất khoảng 6 phút. Pacemaker thử kết nối lại trong lúc node còn POST/boot, fail, rồi bỏ hẳn nếu resource không có `reconnect_interval`. `on-fail=block` không thay thế được: nó chỉ chặn vòng re-fence.

Ca thực tế: chỉ 1 trong 5 node có tham số này. Chỉ lộ khi fence test thật.

## Cách kiểm tra

```bash
for n in compute01 compute02 compute03; do
  echo "$n: $(docker exec hacluster_pacemaker pcs resource config $n | grep -oE 'reconnect_interval=[0-9]+|on-fail=block' | tr '\n' ' ')"
done
```

## Cách sửa

```bash
docker exec hacluster_pacemaker pcs property set maintenance-mode=true   # tránh remote flap
docker exec hacluster_pacemaker pcs resource update compute01 reconnect_interval=60
docker exec hacluster_pacemaker pcs property set maintenance-mode=false
```

### Dọn hậu quả sau MỖI lần fence

```bash
docker exec hacluster_pacemaker pcs resource cleanup compute01
openstack compute service set --enable compute01 nova-compute
# chờ notification 'finished', nếu không sẽ nhận 409
openstack segment host update <segment> <host-uuid> --reserved False
openstack segment host update <segment> <host-uuid> --on_maintenance False
```

## Phòng tránh / bài học

- Diễn tập fence thật định kỳ. Số đo tham khảo: fence 97 s, node SSH lại sau khoảng 6 phút, Ceph `HEALTH_OK` sau 7 phút.
- `openstack segment host list -c ...` in cột theo thứ tự nội bộ, **không** theo thứ tự `-c` bạn gõ. Đọc tên cột trước khi kết luận.
