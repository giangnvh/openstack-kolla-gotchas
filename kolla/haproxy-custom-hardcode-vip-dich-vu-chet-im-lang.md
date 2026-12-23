# Đổi VIP/DC xong, một dịch vụ chết 22 ngày không ai biết ⇒ file HAProxy custom hardcode IP cũ

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · HAProxy/Keepalived · **Mức độ:** cao · **Gặp lần đầu:** 09/2026

## Triệu chứng
Ceph dashboard truy cập ngoài chết 22 ngày. Container `haproxy` `Up (healthy)`, log sạch, không alert.

## Nguyên nhân gốc
Ba thứ cộng lại:
1. File kolla tự sinh lấy bind từ `kolla_external_vip_address`, đổi `globals.yml` là 21 service tự đi theo. File custom trong `services.d/` thì **hardcode IP**.
2. Kolla bật `net.ipv4.ip_nonlocal_bind=1`, nên `bind` lên IP **không còn tồn tại** vẫn thành công.
3. Healthcheck chỉ kiểm process haproxy, không kiểm frontend.

`ss -lnt` *có* dòng LISTEN, nhưng trên IP không ai route tới.

## Cách kiểm tra
Chạy sau **mọi** lần đổi VIP / interface / DC:
```bash
grep -rn '^ *bind' /etc/kolla/config/haproxy/services.d/
grep -E 'kolla_(internal|external)_vip_address' /etc/kolla/globals.yml
docker exec haproxy grep -h '^ *bind' /etc/haproxy/services.d/*.cfg | sort -u   # bản render
ss -lnt | awk '{print $4}' | grep -oE '^[0-9.]+' | sort -u
ip -4 -o addr show | awk '{print $4}'
```
IP LISTEN không có trên node nào và không phải VIP đang giữ = frontend đã chết.

## Cách sửa
Sửa bind về VIP hiện hành, rồi:
```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags haproxy
```
Lệnh này restart cả keepalived/haproxy, VIP sẽ chuyển node và API chập chờn. Đừng chạy giờ cao điểm (xem thêm bài `reconfigure-loadbalancer-vip-trong-19-giay.md`).

## Phòng tránh / bài học
- Đưa file custom vào git. Lỗi gốc ở đây là file chỉ tồn tại trên deploy node nên không ai grep ra khi soát IP.
- File phải nằm trong `services.d/`; đặt thẳng ở `haproxy/` bị bỏ qua.
