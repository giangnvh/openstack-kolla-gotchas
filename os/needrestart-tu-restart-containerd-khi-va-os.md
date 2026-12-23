# Vá OS xong OSD chết, VM chết, HA liệt ⇒ needrestart tự restart `containerd`/`corosync`

> **Môi trường:** Ubuntu 24.04 · Kolla-Ansible · HCI (compute kiêm OSD) · Ceph cephadm · Pacemaker remote + Masakari · **Mức độ:** cao · **Gặp lần đầu:** 07/2026

## Triệu chứng
Vá OS (bằng `unattended-upgrades` hoặc `apt upgrade` gõ tay): hàng loạt container chết dù không ai restart gì. Ceph OSD `Fast Shutdown`, `pacemaker_remote` lost, nova-compute kẹt `disabled`, host kẹt `on_maintenance=True`.

## Nguyên nhân gốc
- `$nrconf{restart}` của needrestart mặc định bị comment. Chạy non-interactive (unattended-upgrades, script, ansible) nó **tự restart mọi service link tới thư viện vừa nâng**. Trên node HCI, `containerd` gánh cả Ceph OSD lẫn container kolla, `corosync` gánh membership.
- `apt-daily-upgrade.timer` bật sẵn, rải ngẫu nhiên khoảng 06:00–06:40, nên nhiều node có thể trúng cùng một buổi sáng.
- Nâng `libc6`, `containerd.io`, `docker-ce`, `libvirt-daemon`, `qemu-system-x86` đều kéo theo restart.

Chuỗi hệ quả: containerd restart → `pacemaker_remote` bị tạo lại → remote node lost → masakari-hostmonitor báo `COMPUTE_HOST STOPPED` → Masakari set `on_maintenance=True`, disable nova-compute → evacuate **fail** vì node vẫn sống (`Compute service of <node> is still in use (HTTP 400)`) → workflow chết giữa chừng, **không rollback**. Từ đó mọi notification sau bị 409 `ignored as the host is already under maintenance`: node chết thật cũng không được evacuate.

Sự cố thật (2 lần trong 1 ngày):
- Sáng sớm, `unattended-upgrades` nâng `libc6`: 2 node kẹt `disabled` + `on_maintenance`, VM sống.
- Trưa, `apt upgrade` gõ tay nâng containerd/docker/libvirt/qemu trên một trong hai node: **65 VM chết**, Ceph degraded 20%. HA không cứu được vì node vẫn đang `on_maintenance` từ sáng.

## Cách kiểm tra
```bash
ansible -i /etc/kolla/multinode control:compute -b -m shell -a \
  'echo timer=$(systemctl is-enabled apt-daily-upgrade.timer 2>&1) \
        periodic=$(apt-config dump APT::Periodic::Unattended-Upgrade | tail -1); \
   grep -h nrconf.*restart /etc/needrestart/conf.d/*.conf'
openstack compute service list
openstack segment host list <segment>     # on_maintenance phải False
```

## Cách sửa
Tắt tự vá, 3 lớp, trên mọi node:

```bash
# 1) mask chứ không chỉ disable (cài lại gói có thể bật lại timer qua preset)
systemctl disable --now apt-daily-upgrade.timer
systemctl mask apt-daily-upgrade.timer apt-daily-upgrade.service

# 2) chặn ở tầng config apt
cat > /etc/apt/apt.conf.d/99-disable-unattended-upgrades <<'CONF'
APT::Periodic::Unattended-Upgrade "0";
APT::Periodic::Download-Upgradeable-Packages "0";
CONF

# 3) QUAN TRỌNG NHẤT: needrestart chỉ liệt kê, không tự restart.
#    Thiếu lớp này thì apt upgrade gõ tay vẫn nổ.
mkdir -p /etc/needrestart/conf.d
cat > /etc/needrestart/conf.d/99-kolla-no-autorestart.conf <<'CONF'
$nrconf{restart} = 'l';
$nrconf{kernelhints} = 0;
CONF
```

Giữ `apt-daily.timer` (chỉ refresh index) để `apt list --upgradable` vẫn dùng được.

Quy trình vá thủ công, **1 node/lần, không song song**:
1. `pcs property set maintenance-mode=true` (trong container `hacluster_pacemaker`).
2. `openstack compute service set <node> nova-compute --disable --disable-reason "OS patching"` rồi live-migrate VM đi.
3. `apt update && apt upgrade`. needrestart giờ chỉ liệt kê.
4. Tự quyết restart service nào. **Không** restart docker/containerd nếu chưa evacuate hết VM và chưa tính tới OSD trên node.
5. `--enable`, rồi `maintenance-mode=false`.
6. Verify mọi host `on_maintenance=False`.

Nếu đã lỡ dính: cleanup resource Pacemaker, enable nova-compute, gỡ `on_maintenance` trong Masakari.

## Phòng tránh / bài học
- Đưa 3 lớp trên vào playbook chuẩn bị OS, đặt **trước** task `apt upgrade`.
- Đánh đổi: OS không còn tự nhận security patch. Phải có lịch vá tay.
