# TRIM xong pool không giảm, xoá backup rồi vẫn còn chỗ bị chiếm ⇒ cinder-backup giữ snapshot nguồn

> **Môi trường:** Cinder 26.2 · cinder-backup Ceph driver, backup sang pool/cụm khác · **Mức độ:** trung bình · **Gặp lần đầu:** 08/2026

## Triệu chứng

- Sau `fstrim`, pool không giảm, thậm chí **tăng**.
- Xoá backup trong Cinder, image backup mất, nhưng snapshot `backup.<backup-uuid>.snap.<ts>` trên volume nguồn vẫn còn.
- Đã tái hiện: HEAD 48 MiB, snapshot giữ 4,9 GiB.

## Nguyên nhân gốc

Driver chụp snapshot mỗi lần backup và giữ làm mốc diff. Xoá backup không dọn nó; khi backup nằm ở pool/cụm khác, nhánh code dọn snapshot không bao giờ chạy. Snapshot giữ mọi block tại thời điểm chụp; discard chỉ tác động HEAD.

## Cách kiểm tra

```bash
rbd du <pool>/volume-<volume-uuid>
rbd snap ls <pool>/volume-<volume-uuid>
```

Đọc `rbd du`: dòng HEAD chỉ là **phần ghi thêm từ snapshot gần nhất**. Dung lượng thật là `<TOTAL>`. `USED` của một dòng snapshot cũng không phải số chỗ lấy lại được khi xoá nó.

## Cách sửa

Chặn tăng trưởng, đặt trong `/etc/kolla/config/cinder/cinder-backup.conf`:

```ini
[DEFAULT]
backup_ceph_max_snapshots = 1
```

Không dọn hồi tố. Snapshot mồ côi phải xoá tay:

```bash
rbd snap rm <pool>/volume-<volume-uuid>@backup.<backup-uuid>.snap.<ts>
```

Xếp lịch **TRIM trước backup**.

## Số đo

Volume 40 GiB, ghi 10 GiB dữ liệu ngẫu nhiên (đừng dùng zero, bị nén còn ~0):

| Mốc | Snapshot | TOTAL | pool STORED |
|---|---|---|---|
| baseline | không | 4,9 GiB | 13 GiB |
| ghi 10 GiB | không | 15 GiB | 23 GiB |
| backup A | S1 = 15 GiB | 15 GiB | 23 GiB |
| xoá file + fstrim | S1 còn | 16 GiB | **24 GiB** |
| backup B | S2 = 5 GiB, S1 tự xoá | 5 GiB | **13 GiB** |

## Phòng tránh / bài học

- `0` nghĩa là giữ không giới hạn, sàn hữu ích là 1.
- Rác sinh trước snapshot chỉ được trả sau chu kỳ backup kế tiếp.
- Đo hiệu quả TRIM khi còn snapshot sẽ luôn ra ~0.
