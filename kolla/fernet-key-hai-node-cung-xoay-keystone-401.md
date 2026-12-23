# Keystone 401 hàng loạt lúc 00:00 Chủ nhật ⇒ hai control cùng xoay fernet key

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · Keystone · **Mức độ:** cao · **Gặp lần đầu:** 11/2026

## Triệu chứng
- Từ 00:00 Chủ nhật, Keystone log khoảng 11 nghìn `Invalid user token`/giờ/node (trước đó gần 0).
- Một client có cache token nhận `HTTP 401` cả buổi sáng. Token mới cấp thì validate chéo 200 trên cả 3 node.

## Nguyên nhân gốc
`/etc/kolla/keystone-fernet/crontab` trên control03 là **bản chép từ control01** (do rsync cả `/etc/kolla`), nên cả hai cùng chạy `fernet-rotate.sh` lúc `0 0 * * 0` rồi `fernet-push.sh` đè key lên nhau.

Lịch đúng do kolla sinh (ví dụ 3 node, `fernet_token_expiry` 1 ngày + `allow_expired_window` 2 ngày): control01 Chủ nhật, control02 thứ Tư, control03 **không có job**.

Cluster tự lành sau vài phút; chỉ client còn giữ token ký bằng key bị ghi đè là kẹt. Race này chỉ lộ khi có client lấy token đúng khe giữa rotate và push, nên không phải tuần nào cũng thấy.

## Cách kiểm tra
```bash
for h in 11 12 13; do echo "== $h"; ssh root@10.0.0.$h 'docker exec keystone_fernet crontab -l | grep rotate;
  docker exec keystone_fernet sh -c "md5sum /etc/keystone/fernet-keys/*"'; done
# đúng: node 1 "* * 0", node 2 "* * 3", node 3 KHÔNG có dòng rotate
```

## Cách sửa
Khôi phục crontab do kolla sinh rồi restart riêng container cron (không phục vụ token nên API không gián đoạn):
```bash
kolla-ansible genconfig -i /etc/kolla/multinode --tags keystone --limit control03
docker restart keystone_fernet      # trên control03
```
`--limit` không làm sai lịch: index lấy từ `groups['keystone']` của inventory.

Key staged `0` lệch giữa các node sau race là vô hại; lần push kế tiếp đồng bộ lại.

## Phòng tránh / bài học
- Không rsync thư mục config render per-host (xem `rsync-ca-etc-kolla-de-config-per-host.md`).
- Client tự viết nên bỏ token cache và lấy lại khi gặp 401.
