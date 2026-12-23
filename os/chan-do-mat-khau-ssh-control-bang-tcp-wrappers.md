# Control bị dò mật khẩu SSH hàng trăm nghìn lần/tuần ⇒ chặn bằng `hosts.allow`, đừng bật ufw vội

> **Môi trường:** Ubuntu 24.04 · node control Kolla-Ansible có IP public · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng
Một control nhận hơn 370.000 lần dò mật khẩu trong 7 ngày.

## Nguyên nhân gốc
Cổng 22 mở cho cả Internet và còn cho đăng nhập bằng mật khẩu (image/cloud-init thường ép `PasswordAuthentication yes`).

## Cách kiểm tra
```bash
journalctl -u ssh --since -1h --no-pager | grep -c 'Failed password'
sshd -T | grep -E '^(passwordauthentication|permitrootlogin) '
ldd /usr/sbin/sshd | grep libwrap      # có libwrap thì hosts.allow/deny mới có tác dụng
```

## Vì sao không bật ufw ngay
- `ufw enable` đặt `DEFAULT_FORWARD_POLICY="DROP"`. Nếu control đang SNAT cho compute ra Internet hoặc tới mạng khác, compute **mất Internet im lặng**, kéo theo chrony và Ceph clock skew.
- Control01 đang LISTEN khoảng 70 cổng (HAProxy, Galera, RabbitMQ, OVN, Prometheus, Pacemaker…) cộng VRRP và Ceph. Quên một cổng là sự cố.

## Cách sửa
Mở sẵn **hai** phiên SSH. Làm từng control một. Viết allow **trước** deny.

```bash
# /etc/hosts.allow — liệt kê đủ: mạng quản trị (ansible, control <-> control), VPN, IP admin (/32)
sshd: 127.0.0.1, 10.0.0.0/24, 10.0.3.0/24, <ip-admin-1>, <ip-admin-2>
```
```bash
echo 'sshd: ALL' > /etc/hosts.deny     # hiệu lực ngay cho kết nối mới, không restart
```
Mở phiên mới để thử. Không vào được: ở phiên cũ gõ `: > /etc/hosts.deny`.

Tắt mật khẩu bằng drop-in (đặt tên `00-` vì sshd lấy giá trị **đầu tiên**), có hẹn giờ rollback:

```bash
B=/root/ssh-backup-$(date +%F); mkdir -p "$B" && cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.d "$B/"
rm -f /etc/ssh/sshd_config.d/50-cloud-init.conf
cat > /etc/ssh/sshd_config.d/00-nopassword.conf <<'CONF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
CONF
sshd -t
systemd-run --unit=ssh-rollback --on-active=15min \
  bash -c "rm -f /etc/ssh/sshd_config.d/00-nopassword.conf; cp -a $B/sshd_config.d/. /etc/ssh/sshd_config.d/; systemctl restart ssh"
systemctl restart ssh
# thử phiên mới bằng key, OK thì: systemctl stop ssh-rollback.timer
```

Kết quả đo **chỉ sau bước `hosts.allow`/`hosts.deny`**: `Failed password` khoảng 398/giờ → **0**, kẻ dò bị `refused connect` trước bước xác thực.

## Phòng tránh / bài học
- IP egress dùng chung (CI, VPN công ty) trong allowlist vẫn là rủi ro, nên tắt mật khẩu quan trọng hơn allowlist.
- libwrap không báo lỗi khi gõ sai IP, chỉ báo sai cú pháp.
- Nếu áp lên **compute** có Pacemaker probe SSH từ control: allow phải gồm mạng của 3 control, ghi trước deny, và bật `pcs node maintenance` trước. Thiếu là probe fail hàng loạt và node bị fence.
- Cần chặn ở tầng packet thì dùng rule `iptables` chỉ bắt `tcp/22`, khớp theo nguồn, có timer rollback, không đổi policy INPUT/FORWARD.
