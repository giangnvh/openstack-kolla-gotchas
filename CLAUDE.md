# CLAUDE.md

Hướng dẫn cho Claude Code khi làm việc với repo này.

## Repo này là gì

`openstack-kolla-gotchas` là kho kiến thức **PUBLIC** trên GitHub (`github.com/giangnvh/openstack-kolla-gotchas`).
Nó ghi lại các lỗi đã gặp khi vận hành OpenStack bằng Kolla-Ansible trên production, kèm cách sửa, để chia sẻ
với cộng đồng OpenStack Việt Nam. Repo chỉ có tài liệu Markdown: không code ứng dụng, không build, không test.

Nội dung được chắt lọc từ một repo vận hành **nội bộ (private)**. Repo này được gắn vào repo đó dạng git submodule.
Bài viết là bản đã ẩn danh. Không bao giờ chép nguyên văn tài liệu nội bộ vào đây.

Môi trường gốc của các bài: OpenStack 2025.1 (Epoxy), Kolla-Ansible 21.x, Ubuntu 24.04, Ceph Squid 19.2 (cephadm),
mô hình HCI (compute kiêm OSD), HA bằng Pacemaker remote + STONITH IPMI + Masakari, Neutron OVN.

## Cấu trúc

```
README.md          # giới thiệu + MỤC LỤC toàn bộ bài (phải cập nhật khi thêm/xoá/đổi tên bài)
CONTRIBUTING.md    # mẫu bài + quy tắc ẩn danh cho người đóng góp
LICENSE            # CC BY 4.0
ceph/              # cephadm, OSD, mon, hiệu năng; bài nổi bật: doi-ip-mon-ceph-trong-openstack.md
ha/                # Pacemaker, STONITH, Masakari, BMC
nova-cinder/       # Nova, Cinder, Placement, libvirt, image
network/           # Neutron/OVN, bond, VLAN, MTU, SNAT, security group
kolla/             # cấu hình Kolla-Ansible, HAProxy/Keepalived, MariaDB, Keystone, sync config
monitoring/        # Prometheus, Alertmanager, exporter
os/                # kernel, sysctl, vá OS, chrony, SSH
quota/             # quota Nova, unified limits
kolla-bugs/        # bug-NN-*.md: bug của Kolla-Ansible 2025.1 + workaround + trạng thái upstream
```

Một lỗi = một file. Tên file tiếng Việt không dấu, kebab-case. Bài liên quan link nhau bằng đường dẫn tương đối.

## Mẫu bài (bắt buộc)

```
# <Triệu chứng ⇒ nguyên nhân, ngắn>

> **Môi trường:** … · **Mức độ:** cao/trung bình/thấp · **Gặp lần đầu:** MM/YYYY

## Triệu chứng
## Nguyên nhân gốc
## Cách kiểm tra        # lệnh cụ thể trong khối ```bash
## Cách sửa             # lệnh theo thứ tự, nêu cách quay lại nếu có
## Phòng tránh / bài học
## Tham khảo            # chỉ link công khai: docs.openstack.org, bugs.launchpad.net, opendev.org, docs.ceph.com…
```

Văn phong: tiếng Việt, kỹ sư viết cho kỹ sư, câu ngắn, không văn dịch. Giữ số đo thật (thời gian, IOPS, latency,
số VM). Chỉ viết điều đã kiểm chứng; chỗ nào là suy luận/khuyến nghị thì ghi rõ.

## ẨN DANH — quy tắc cứng (repo PUBLIC, đã đẩy lên là coi như lộ vĩnh viễn)

Mọi nội dung thêm vào phải thay hoặc xoá:

| Loại | Thay bằng |
|---|---|
| Mạng quản trị / Ceph public | `10.0.0.0/24` (control `10.0.0.11–13`, VIP nội bộ `10.0.0.10`, compute `10.0.0.21…`) |
| Ceph cluster / storage khác | `10.0.1.0/24` / `10.0.2.0/24` |
| Public, VIP ngoài | `203.0.113.0/24` (VIP `203.0.113.10`) |
| Dải IP VM khách | `198.51.100.0/24` |
| BMC / IPMI | `192.0.2.0/24` |
| Cụm backup ở DC khác | `172.16.0.0/24` |
| Hostname node | `control01–03`, `compute01…` (đánh số theo thứ tự xuất hiện trong bài), `backup01…` |
| UUID thật | `<instance-uuid>`, `<volume-uuid>`, `<secret-uuid>`… |
| Mật khẩu, token, webhook, key | không bao giờ ghi; lệnh đọc secret dùng biến (`$PASS`) |

Xoá hẳn: tên công ty và domain nội bộ, tên/mã khách hàng và VM khách, mã đợt chuyển đổi, tên người, email, mã
task/ticket, link và đường dẫn nội bộ, tên công cụ/portal nội bộ, tên nhà cung cấp nền tảng cũ, tên thiết bị mạng
của DC. Không ghi tình trạng bảo mật thật của hạ tầng (vd "chưa tắt đăng nhập mật khẩu").

Trước mỗi lần push: chạy script quét rò rỉ ở repo cha (nằm ngoài repo này vì danh sách từ khoá của nó là thông tin
nội bộ) và đọc lại diff. Có dòng nghi lọt thì sửa xong mới push.

## Quy trình thêm / sửa bài

1. Viết hoặc sửa file theo mẫu, đúng thư mục chủ đề.
2. Cập nhật mục lục trong `README.md` (và số bài ở đầu README) nếu thêm, xoá hoặc đổi tên bài.
3. Kiểm link tương đối không hỏng.
4. Quét rò rỉ, đọc lại `git diff`.
5. Commit message tiếng Việt, mô tả bài thêm/sửa. Author của repo này là `giangnvh89@gmail.com` (đặt trong
   `git config` local). Chỉ commit/push khi người dùng yêu cầu.
6. Push: `git -c credential.helper='!gh auth git-credential' push` (gh đăng nhập tài khoản `giangnvh`).
   Sau khi push, repo cha cần commit con trỏ submodule mới.
