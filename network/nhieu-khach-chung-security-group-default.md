# VM dính security group `default` của project khác (kể cả project đã xoá) ⇒ tra SG theo tên bằng token admin

> **Môi trường:** OpenStack 2025.1 · Neutron/OVN · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng
- Xem rule SG của một VM thấy báo "SG thuộc project khác project của VM".
- Project chủ SG đã bị xoá trong Keystone nhưng SG `default` của nó vẫn gắn trên **21/29** port VM production.
- Không lỗi, không log, VM vẫn chạy bình thường.

## Nguyên nhân gốc
- Công cụ tự động chạy bằng tài khoản admin resolve SG bằng `GET /security-groups?name=default` rồi lấy phần tử đầu. Admin thấy `default` của **mọi** project (cụm này có 20 SG cùng tên `default`).
- Nova `addSecurityGroup {name}` cũng tra tên trong project của **token**, cùng lớp lỗi.
- Neutron **không dọn tài nguyên khi project bị xoá**.

Vấn đề sâu hơn: SG là tài nguyên theo project. Nếu nhiều khách dùng chung một project thì họ chung một `default`: xoá một rule là đổi firewall của tất cả. SG là tập allow **cộng dồn**, nên gắn thêm SG "siết" cạnh một SG allow-all vẫn là allow-all. Muốn siết một VM phải **gỡ `default` khỏi port**.

## Cách kiểm tra
Liệt kê port đang gắn SG của project khác:

```bash
source /opt/kolla-ansible/bin/activate && source /etc/kolla/admin-openrc.sh
python3 - <<'PY'
import openstack; c=openstack.connect()
sg={g.id:g for g in c.network.security_groups()}
for p in c.network.ports(device_owner="compute:nova"):
    for s in p.security_group_ids or []:
        if s in sg and sg[s].project_id!=p.project_id: print(p.id, p.device_id, sg[s].name, sg[s].project_id)
PY
```

## Cách sửa
Giải pháp gốc: mỗi khách một project. Nếu buộc phải dùng chung: **mỗi VM một SG** (`vm-<tên>`).

1. Công cụ tạo VM luôn lọc SG theo `project_id`, tạo SG riêng cho VM, không gắn `default`.
2. Với VM đang chạy, đổi theo **2 bước trên từng port**: thêm SG mới trước, gỡ `default` sau. Port không lúc nào thiếu allow-all. Nếu SG mới là tập cha của SG cũ thì không cắt kết nối (OVN đổi ACL theo port group, conntrack đã lập giữ nguyên).
3. Viết script có dry-run mặc định, chạy canary một VM, ghi trạng thái cũ để revert.

Đo thật trên 29 VM / 29 port: ping 0,2 giây/gói suốt lúc đổi, **0 gói mất** (868/868 và 866/866).

## Phòng tránh / bài học
- **Rule tạo bằng token admin tính vào quota của project `admin`**, không phải project chứa SG, vì Neutron gán `project_id` của rule theo token. Lần đổi hàng loạt để lại 56 rule thuộc `admin`, quota `security_group_rule` của `admin` đầy 100/100 và tạo VM ở `admin` hỏng với `Quota exceeded for resources: ['security_group_rule']`. Khi tạo rule bằng API luôn truyền `project_id` của SG.
- `project_id` của rule bất biến: muốn sửa chủ phải xoá rồi tạo lại (đụng firewall máy đang chạy). Cân nhắc nâng quota thay vì sửa.
- Mô hình mỗi VM một SG sẽ chạm quota mặc định (10 SG / 100 rule):
```bash
openstack quota set --secgroups -1 --secgroup-rules -1 <project>
openstack security group rule list --project <admin-project-id> -c "Security Group"   # soát rule sai chủ
```
