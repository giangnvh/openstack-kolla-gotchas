# Thêm compute node vào cụm có HA ⇒ các bẫy chỉ lộ khi làm thật

> **Môi trường:** OpenStack 2025.1 · Kolla-Ansible 21.x · image hacluster tự build ở registry nội bộ · Ceph cephadm · HCI · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng, nguyên nhân, cách sửa

| Bẫy | Hậu quả / nguyên nhân | Cách đúng |
|---|---|---|
| `kolla-ansible pull` luôn fail ở task pull hacluster | Image tự build nằm ở registry chỉ nghe loopback. Play dừng nên image của các role sau không được kéo | `docker save` từ node cũ, `docker load` lên node mới, rồi `pull --skip-tags hacluster`. So lại số image |
| Playbook sync SSH key ghi đè `known_hosts` của 3 control | Mất host key của máy khác, gãy script/cron SSH | `ssh-keyscan >> known_hosts` và append pubkey, không chép đè |
| Probe `rbd` chạy `rbd ls vms` trên host compute | Host mới thiếu `ceph-common`, `ceph.conf`, keyring: `rbd:FAIL` = +3 điểm thường trực, thêm load cao là **fence oan** | Cài `ceph-common`, chép `/etc/ceph`; kiểm score = 0 **trước** khi bật `enable_fence` |
| `pcs constraint ... score=-INFINITY` | pcs 0.11 báo `invalid score`, probe không có constraint | [Xem bài constraint](probe-ocf-bi-chay-tren-remote-node.md) |
| `deploy --limit <node>` với hacluster | `stonith-enabled` bị đặt lại `false` | [Đặt lại ngay sau deploy](reconfigure-hacluster-reset-stonith-enabled.md) |
| `maintenance-mode` cả cụm trong lúc deploy | Node chết thật trong cửa sổ đó không ai cứu | Giữ ngắn (đo thực tế 7–12 phút) |
| nova-compute mới `enabled` | Scheduler xếp VM thật lên ngay (10 VM trong 5 giờ) | `compute service set --disable` nếu còn muốn diễn tập |
| Đĩa còn LVM của nền tảng cũ | Ceph thấy `Has partitions`; `wipefs` xong vẫn còn map device-mapper | Gate theo serial, `vgremove` và `dmsetup remove` **trước** `wipefs` |
| Ansible/script chờ tiến trình bằng `pgrep -f` | Vòng chờ khớp chính shell đang chạy nó, không bao giờ thoát | Dùng `pgrep -x` hoặc kiểm khoá/marker file |

## Cách kiểm tra trước khi bật `enable`

```bash
docker exec hacluster_pacemaker pcs resource debug-monitor probe-compute01 --full | grep score=
docker exec hacluster_pacemaker pcs property config | grep stonith-enabled
docker exec nova_compute rbd --version
```

## Phòng tránh / bài học

- Kiểm CPU model trước: [node CPU đời mới không live-migrate được](../nova-cinder/cpu-doi-moi-khong-live-migrate.md).
- So image ID với node cũ: [tag image bị build lại](../nova-cinder/tag-image-kolla-bi-build-lai.md).
- Kiểm BMC: [BMC trùng IP](bmc-trung-ip-fence-nham-node.md), [Power Restore](bmc-power-restore-always-off.md).
