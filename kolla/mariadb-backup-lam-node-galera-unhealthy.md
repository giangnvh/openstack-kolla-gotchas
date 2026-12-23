# MariaDB `unhealthy`, `DONOR/DESYNCED` cả nửa tiếng ⇒ `mariadb-backup` đang khoá node

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · MariaDB Galera · ProxySQL · **Mức độ:** trung bình · **Gặp lần đầu:** 10/2026

## Triệu chứng
Trong lúc backup, một node Galera ở `DONOR/DESYNCED` (`wsrep_local_state=2`), container `unhealthy` ("Galera not synced"), ProxySQL đưa node đó sang offline. Đo: **37 phút** cho DB khoảng 118 MB (gz 20 MB).

## Nguyên nhân gốc
`mariabackup --backup` giữ `BACKUP STAGE BLOCK_DDL`, Galera desync node bị khoá suốt lúc chép.

Lưu ý: mariabackup chép **volume dữ liệu trên host chạy container**, còn kết nối SQL đi qua `database_address` (VIP → ProxySQL). Node bị khoá có thể **không phải** node đang bị chép file.

## Cách kiểm tra
```bash
grep -E "Desyncing and pausing|Server desynched" /var/log/kolla/mariadb/mariadb.log | tail
```
Trong processlist, vài connection của user backup ở `Sleep` hàng nghìn giây là bình thường.

## Cách xử lý
- **Đừng** `docker restart mariadb` giữa chừng: hỏng backup và ép SST.
- Sau backup, kiểm node nào đã bị khoá. Nếu node bị khoá khác node chép file thì **đừng dùng bản đó làm bản restore chuẩn** (đã gặp một lần, chưa giải thích được vì sao khoá rơi vào node đang giữ VIP).

## Phòng tránh / bài học
- Chạy backup ngoài giờ cao điểm, chỉ cài cron trên **một** node.
- Tự kiểm file sau backup (xem `mariadb-backup-kolla-exit-0-ma-khong-co-file.md`).
