# `LibvirtDown` critical mà libvirt không chết ⇒ scrape timeout vì ổ đĩa chậm ở node khác

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · Prometheus · libvirt-exporter · Ceph RBD (HDD) · **Mức độ:** cao · **Gặp lần đầu:** 09/2026

## Triệu chứng
Alert `LibvirtDown` bắn trên 3 compute. `nova_libvirt` 0 restart, VM chạy đủ, `min_over_time(libvirt_up[14d]) == 1`.

## Nguyên nhân gốc
Ổ HDD trên một **node thứ tư** có 23 grown defect, commit latency 565 ms → slow ops trên pool HDD → RBD I/O treo → libvirt-exporter (hỏi libvirtd block stats từng domain) trả lời quá 10 s → `up == 0`.

`up` chỉ nói "scrape được không". Mọi exporter phải hỏi backend (libvirt, DB, mgr) đều vậy: backend chậm thì `up == 0`.

Đính chính về sau: cụm lúc đó còn bị hạ `bluestore_cache_kv_ratio` xuống 0.2, làm cả 12 HDD OSD chậm. 565 ms là **hai nguyên nhân chồng nhau**.

## Cách kiểm tra
```bash
# Đúng trần timeout (mặc định 10s) = TIMEOUT; refused thì rất nhỏ. Bình thường 0,26–0,50s
scrape_duration_seconds{job="libvirt_exporter"}
ceph osd perf | sort -k2 -n -r | head                   # OSD nào lệch hẳn đàn
smartctl -a /dev/sda | grep -E "Elements in grown defect list|new blocks reassigned|power on time"
smartctl -l background /dev/sda                          # lịch sử quét nền
```

## Cách sửa
- Alert: dùng metric của exporter (`libvirt_up`) cho "service chết". `up == 0` chỉ nên nói "mù metric", và join thêm trạng thái container.
- Đĩa: xử lý OSD/ổ chậm (đặt `primary-affinity 0`, hoặc out và thay sau khi đo đối chứng).

## Phòng tránh / bài học
Các bẫy khi truy:
1. `SMART Health Status: OK` trên ổ SAS không chứng minh ổ khoẻ. So defect list với ổ cùng model, cùng host (ở đây 23 so với 0).
2. `ceph tell osd.N perf dump` là trung bình **cả đời**: báo 0,17 ms trong khi ổ đang 565 ms. Dùng `ceph osd perf`.
3. `dump_blocked_ops` ghi `waiting for sub ops` chỉ nói op kẹt **ở đâu**, không nói **ai** gây kẹt.
4. `ceph osd perf` chỉ nói OSD nào chậm, không nói vì sao. Đối chiếu `iostat`: ổ hỏng thì `w_await`/`%util` cao; cache RocksDB đói thì đĩa rảnh mà thread OSD 100% CPU.
5. Đừng đo latency khi self-test đang chạy (đo được 263 ms mọi mẫu, test xong còn 13 ms). Kiểm `smartctl -l selftest`.
6. Một Prometheus scrape 2 cụm Ceph thì luôn ghim `job="ceph"`, nếu không `osd.2` của hai cụm trộn vào nhau.
