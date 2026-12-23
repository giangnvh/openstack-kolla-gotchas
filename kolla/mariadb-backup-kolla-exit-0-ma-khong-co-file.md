# `mariadb-backup` trả exit 0 mà không có file, hoặc fail không log ⇒ chưa bật biến / ProxySQL chưa có user backup

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · MariaDB · ProxySQL · **Mức độ:** cao · **Gặp lần đầu:** 09/2026

## Triệu chứng
- `kolla-ansible mariadb-backup` trả exit 0 nhưng `changed=0`, `skipped=2`, không tạo gì.
- Sau khi bật `enable_mariabackup` và `deploy -t mariadb`: `Container exited with non-zero return code 1`, không có thông báo lỗi thật (task đặt `remove_on_exit: True` nên log mất theo container).

## Nguyên nhân gốc
1. `enable_mariabackup` chưa bật thì task bị skip.
2. Backup đi qua VIP, tức qua ProxySQL. Role `mariadb` sinh file user ProxySQL cho user backup nhưng **không restart proxysql**, runtime chưa biết user: `ProxySQL Error: Access denied for user 'backup_shard_0'@'<ip>'`.

## Cách kiểm tra
```bash
ls -lhR /var/lib/docker/volumes/mariadb_backup/_data/
docker exec mariadb mysql -u"$BU" -p"$BP" -h 10.0.0.10 -P 3306 -e 'SELECT CURRENT_USER(), @@hostname;'
```

## Cách sửa
Restart `proxysql` từng node, hoặc nạp user vào runtime không gián đoạn (ProxySQL **không sync user giữa các node**, làm cả 3):

```bash
AP=$(grep -oP 'admin_credentials:\s*"\K[^"]+' /etc/kolla/proxysql/proxysql.yaml)
U=${AP%%:*}; P=${AP#*:}
# kiểm trước: bảng mysql_users phải có user. LOAD ... TO RUNTIME nạp TOÀN BỘ bảng;
# bảng rỗng thì lệnh LOAD xoá sạch runtime.
BU=$(awk -F'[[:space:]]*=[[:space:]]*' '/^user/{print $2}' /etc/kolla/mariabackup/my.cnf)
BP=$(awk -F'[[:space:]]*=[[:space:]]*' '/^password/{print $2}' /etc/kolla/mariabackup/my.cnf)
[ -n "$BU" ] || exit 1
for h in 11 12 13; do
  docker exec mariadb mysql -u"$U" -p"$P" -h 10.0.0.$h -P 6032 -e "
    INSERT OR REPLACE INTO mysql_users
      (username, password, active, default_hostgroup, transaction_persistent, max_connections)
    VALUES ('$BU', '$BP', 1, 0, 1, 10000);
    LOAD MYSQL USERS TO RUNTIME;
    SAVE MYSQL USERS TO DISK;"
done
```
`default_hostgroup` phải là 0 (writer).

Bẫy đã dính: `my.cnf` viết `user = ...` có khoảng trắng; regex `user=` trả chuỗi rỗng và chèn một user rỗng vào cả 3 ProxySQL. Dọn bằng `DELETE FROM mysql_users WHERE username = '';` rồi LOAD/SAVE. Luôn in username ra trước khi INSERT.

## Phòng tránh / bài học
Đừng tin exit code. Sau mỗi lần backup kiểm: `last_full_file` có đổi, file không rỗng, `gzip -t` qua, magic byte là `XBSTCK01`.
```bash
F=$(cat /var/lib/docker/volumes/mariadb_backup/_data/last_full_file)
H=/var/lib/docker/volumes/mariadb_backup/_data/${F#/backup/}
gzip -t "$H" && zcat "$H" | head -c 8; echo
```
- Ghi mốc thành công ra textfile của node_exporter để alert khi quá 2 ngày không có bản mới.
- Kolla **không tự dọn** bản cũ; cần script xoay vòng (không xoá bản mà `last_full_file` đang trỏ).
