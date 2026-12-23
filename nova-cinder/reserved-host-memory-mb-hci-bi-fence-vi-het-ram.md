# Node HCI bị fence vì hết RAM ⇒ `reserved_host_memory_mb` không tính OSD và page cache

> **Môi trường:** OpenStack 2025.1 · Kolla-Ansible 21.x · HCI, `osd_memory_target` 4 GiB · `ram_allocation_ratio` 1.0 · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng

Node 251 GiB, 34 VM = đúng 223 GiB (reserved 28 GiB):

- `MemAvailable` 1–3 GiB suốt, page cache 0,2–0,5 GiB.
- Không OOM-kill, không swap. Major fault 530/s, journald "Under memory pressure".
- libvirtd treo, hơn 20 tiến trình D-state, load tăng, probe HA đạt ngưỡng ⇒ **fence**.

HA evacuate đúng 34 VM. Cái sai là công thức.

## Nguyên nhân gốc

Kolla không đặt `reserved_host_memory_mb`, default chỉ **512 MB**, trong khi mỗi OSD giữ khoảng 4 GiB. Nova xếp VM tới đúng GiB cuối. Công thức `số OSD × 4096 + 4096` vẫn thiếu:

- kernel + slab 2–5 GiB
- daemon Kolla/OVS/libvirt khoảng 3 GiB
- overhead QEMU ngoài RAM khách 150–300 MB mỗi VM
- page cache tối thiểu khoảng 8 GiB, thiếu là thrash

Scheduler (RAM weigher) dồn VM vào node trống nhất, nên node mới join là nạn nhân đầu; sau evacuate thì node nhận VM là nạn nhân kế.

Cũng đừng để `osd_memory_target_autotune` mặc định trên HCI: nó cấp khoảng 34 GB mỗi OSD.

## Cách kiểm tra

```bash
free -g; grep -E "MemAvailable|AnonPages" /proc/meminfo
RP=$(curl -s -H "X-Auth-Token: $TOK" "http://10.0.0.10:8780/resource_providers?name=compute01" | jq -r '.resource_providers[0].uuid')
curl -s -H "X-Auth-Token: $TOK" -H "OpenStack-API-Version: placement 1.39" \
  "http://10.0.0.10:8780/resource_providers/$RP/inventories" | jq '.inventories.MEMORY_MB'
```

## Cách sửa

```
reserved_host_memory_mb = số_OSD × 4096 + 24576
# node > 40 VM nhỏ: cộng thêm 4096. Không bật KSM/swap để "lách".
```

Đặt theo host trong `/etc/kolla/config/nova/<hostname>/nova.conf`:

```ini
[DEFAULT]
reserved_host_memory_mb = 49152
```

```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags nova --limit compute01
```

Chỉ `nova_compute` restart. Placement vẫn nhận giá trị mới kể cả khi node đang cấp quá `total − reserved`; node chỉ ngừng nhận VM mới. Khi đó nên live-migrate bớt.

Sau một lần fence: **nâng reserved trước, `--enable` nova-compute sau**.

## Phòng tránh / bài học

- Alert: `MemAvailable` < 8 GiB quá 10 phút (warning), < 4 GiB quá 5 phút (critical). Node của chúng tôi dưới 3 GiB hơn 45 phút trước khi chết mà không alert nào báo.
- Sau evacuate kiểm [allocation mồ côi](placement-allocation-mo-coi-sau-evacuate.md).
