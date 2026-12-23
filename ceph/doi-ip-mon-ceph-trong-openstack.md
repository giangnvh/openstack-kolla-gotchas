# Dời/đổi IP mon Ceph trong OpenStack ⇒ VM hard reboot/soft reboot trỏ vào mon đã chết, live migrate fail

> **Môi trường:** OpenStack 2025.1 · Kolla-Ansible 21.x · Ubuntu 24.04 · Ceph Squid 19.2 (cephadm) · HCI · Pacemaker + Masakari · **Mức độ:** cao · **Gặp lần đầu:** 12/2026

Bài này ghi lại một lần dời cả 5 mon (và 2 mgr) sang 5 node khác trên cụm 24 compute, khoảng 800 volume RBD đang gắn.

Ví dụ dùng trong bài:

- mon cũ: `10.0.0.21`–`10.0.0.25`
- mon mới: `10.0.0.26`–`10.0.0.30`
- control: `10.0.0.11`–`10.0.0.13`

## Triệu chứng

Điểm nguy hiểm: **ngay sau khi dời mon, mọi thứ trông bình thường**. VM đang chạy không sao, vì librbd theo dõi monmap sống. Lỗi chỉ nổ về sau:

- Hard reboot, start VM đang tắt, reboot host, resume: VM không mở được đĩa.
- Soft reboot (`server reboot` không `--hard`, nút Soft Reboot trên Horizon): VM treo khoảng **5 phút**, rồi Nova log `Failed to soft reboot instance. Trying hard reboot` mới lên. Đo trên VM test: **5 phút 15 giây** (hết `client_mount_timeout` 300 s).

- Live migrate VM có config drive trên RBD: fail sau khoảng **5 phút**. QEMU ở đích không mở được `vms/<instance-uuid>_disk.config` (`Connection timed out`). VM không có config drive thì migrate bình thường. Một VM migrate fail kiểu này còn bị kẹt ở nguồn: ngừng ghi đĩa, mạng về 0, vẫn đốt CPU, chỉ hard reboot mới cứu được.

Reboot từ bên trong guest không dính, vì tiến trình QEMU được giữ nguyên.

## Nguyên nhân gốc

IP mon được lưu ở **4 lớp độc lập**. Đổi một lớp không làm đổi các lớp còn lại.

| Lớp | Nằm ở đâu | Ai đọc | Tự làm mới khi nào |
|---|---|---|---|
| (a) `ceph.conf` | `/etc/kolla/config/{nova,cinder,glance}/ceph.conf`, `/etc/ceph/` trên host | Container dịch vụ: VM mới, attach mới, migrate | Không, phải `reconfigure` |
| (b) `connection_info` | `nova.block_device_mapping` và `cinder.volume_attachment` | Hard reboot, start, resume (Nova dựng XML từ đây) | Live/cold migrate, evacuate, unshelve, attach mới |
| (c) XML lưu của libvirt | `virsh dumpxml --inactive` trên compute | **Soft reboot** | Hard reboot, start |
| (d) XML đang chạy (config drive) | `virsh dumpxml` trên compute | **Live migrate** (gửi sang đích) | Chỉ hard reboot, stop/start. Live migrate **không** làm mới |

Giải thích lớp (b): Nova lưu danh sách mon **lúc attach**. `_hard_reboot` dựng XML từ `block_device_info`, lấy `source_hosts = connection_info['data']['hosts']` (`nova/virt/libvirt/volume/net.py`). Trong lần này, 100 % bản ghi RBD (795 BDM) vẫn giữ 5 mon cũ.

Giải thích lớp (c): soft reboot = shutdown + `guest.launch()` **chính bản XML lưu**. Sửa BDM xong, XML lưu vẫn giữ mon cũ (776/776 domain lúc kiểm).

Giải thích lớp (d): live migrate lấy **XML đang chạy** ở nguồn, sửa một số phần rồi gửi sang đích (`get_updated_guest_xml` trong `nova/virt/libvirt/migration.py`). Ổ volume được viết lại theo BDM (`_update_volume_xml`), nên lớp (b) đúng là đủ cho volume. Nhưng config drive trên RBD là đĩa của image backend, **không hàm nào viết lại nó**: đích nhận nguyên danh sách mon lúc VM khởi động. Migrate xong, XML lưu ở đích cũng thành bản đó, nên migrate không tự chữa được. Trong lần này, **628/770 VM** đang chạy bị dính. Chỉ các VM khởi động sau khi dời mon là sạch.

## Cách kiểm tra

```bash
# (a) client đang trỏ mon nào
ceph mon dump
grep -r mon_host /etc/kolla/config/*/ceph.conf /etc/ceph/ceph.conf

# (b) đếm bản ghi còn IP cũ (chạy trên control có container mariadb, $PW = database_password)
docker exec mariadb mysql -uroot -p"$PW" -N -e "
  SELECT COUNT(*) FROM nova.block_device_mapping WHERE deleted=0 AND connection_info LIKE '%10.0.0.21%';
  SELECT COUNT(*) FROM cinder.volume_attachment  WHERE deleted=0 AND connection_info LIKE '%10.0.0.21%';"

# (c) XML lưu trên từng compute
for u in $(docker exec nova_libvirt virsh list --all --uuid); do
  docker exec nova_libvirt virsh dumpxml --inactive "$u" | grep -q "name='10.0.0.21'" && echo "$u"
done

# (d) config drive trong XML ĐANG CHẠY (VM nào in ra là live migrate sẽ fail)
for u in $(docker exec nova_libvirt virsh list --uuid); do
  docker exec nova_libvirt virsh dumpxml "$u" | grep -A7 "_disk.config" | grep -q "name='10.0.0.21'" && echo "$u"
done
```

## Cách sửa — thứ tự an toàn

Nguyên tắc: **giữ ít nhất một mon ở IP cũ cho tới khi cả 3 lớp đã sang IP mới**. Còn một mon cũ sống thì client dùng cấu hình cũ vẫn lấy được monmap mới.

### 0. Chuẩn bị

- Sao lưu `ceph.conf`, `ceph orch ls --export`, monmap, và hai bảng `block_device_mapping`, `volume_attachment`.
- Chọn chỗ đặt mon mới. Kiểm % trống của `/` (cảnh báo `MON_DISK_LOW` tính theo % trống).

```bash
ceph orch ls --export > orch-before.yaml
ceph mon getmap -o monmap.before
```

### 1. Đổi từng mon một

Placement tường minh, mỗi lần thay đúng 1 host, đợi quorum đủ 5 rồi mới đi tiếp. Nên cách nhau ít nhất 1 phút.

```bash
ceph orch apply mon --placement="compute02 compute03 compute04 compute05 compute06"
ceph quorum_status -f json | jq '.quorum_names'   # đủ 5, có compute06, không còn compute01
```

Gate tự động (rút gọn):

```bash
#!/bin/bash
# monstep.sh "<placement>" <host_vao> <host_ra>
PL="$1"; IN="$2"; OUT="$3"
ceph orch apply mon --placement="$PL" || exit 1
for i in $(seq 1 60); do
  sleep 10
  Q=$(ceph quorum_status -f json | jq -r '.quorum_names|sort|join(",")')
  N=$(ceph mon dump -f json 2>/dev/null | jq '.mons|length')
  if echo ",$Q," | grep -q ",$IN," && ! ceph mon dump 2>/dev/null | grep -q "mon.$OUT$" \
     && [ "$N" = 5 ] && [ "$(echo $Q | tr , '\n' | wc -l)" = 5 ]; then
    echo "OK quorum=$Q"; exit 0
  fi
done
echo TIMEOUT; ceph -s; exit 1
```

Đã gặp trong lúc làm:

- Một mon cũ crash một lần khi gỡ rank (`ceph_assert` trong `MonMap::get_name`). Nó tự lên lại.
- Có lần cephadm gỡ mon cũ **trước** khi thêm mon mới (monmap còn 4 trong khoảng 2 phút). Đừng gộp nhiều thay đổi vào một lần apply.

Mgr, Grafana và label `_admin` dời tương tự. **Đọc [bẫy gỡ label `_admin`](go-label-admin-cephadm-mat-keyring-admin.md) trước khi gỡ.**

```bash
ceph orch apply mgr --placement="compute06 compute08"
ceph mgr fail                                   # nếu active còn ở node cũ
ceph orch host label add compute06 _admin       # thêm trước, gỡ sau
```

Giữ lại một mon cũ. Ví dụ tạm chạy 6 mon (5 mới + 1 cũ).

### 2. Lớp (a): phân phối `ceph.conf` mới

```bash
ceph config generate-minimal-conf
# ghi vào /etc/kolla/config/{nova,cinder,glance}/ceph.conf và /etc/ceph/ceph.conf trên 3 control + mọi compute
kolla-ansible reconfigure -i /etc/kolla/multinode --tags nova,cinder --limit compute01
kolla-ansible reconfigure -i /etc/kolla/multinode --tags glance --limit control01
```

- Compute làm cuốn chiếu từng node, bật Pacemaker maintenance trước, tắt sau. Cuốn chiếu lâu thì có thể bật `pcs property set maintenance-mode=true` cả cụm; nhớ tắt khi xong. Trong lúc đó không node nào được fence.
- Kiểm kết quả bằng cách **kết nối RADOS thật trong container**, không chỉ `grep`:

```bash
docker exec nova_compute python3 -c "import rados;c=rados.Rados(conffile='/etc/ceph/ceph.conf',rados_id='cinder');c.connect(timeout=15);print(c.get_fsid());c.shutdown()"
```

- `reconfigure --tags cinder` chỉ restart `cinder_volume`. `cinder_backup` dùng cluster riêng thì không đổi config.
- Soát client ngoài Kolla: mount krbd trên host, agent snapshot/backup tự viết, job Prometheus scrape mgr `:9283`, backend HAProxy của Ceph dashboard.

### 3. Lớp (b): sửa `connection_info` trong DB

Với VM **đã tắt**, có lệnh chính thống `nova-manage volume_attachment refresh`. Lệnh này từ chối VM đang chạy (`must be stopped`). Với hàng trăm VM đang chạy, chúng tôi sửa thẳng JSON trong DB. Đây là can thiệp ngoài API: **sao lưu 2 bảng trước** và thử trên VM test.

Chú ý định dạng khác nhau: Nova bọc trong `data.hosts`; Cinder `volume_attachment` để **phẳng** (`hosts` ở cấp gốc).

```python
#!/usr/bin/env python3
# fix-bdm-monhosts.py (rút gọn) — mặc định DRY-RUN, thêm --apply để ghi
import base64, json, subprocess, sys

NEW = ["10.0.0.26", "10.0.0.27", "10.0.0.28", "10.0.0.29", "10.0.0.30"]
PORTS = ["6789"] * len(NEW)
APPLY = "--apply" in sys.argv
PW = next(l.split(":", 1)[1].strip().strip('"') for l in open("/etc/kolla/passwords.yml")
          if l.startswith("database_password"))

def sql(q):
    r = subprocess.run(["docker", "exec", "-i", "mariadb", "mysql", "-uroot", f"-p{PW}", "-N", "-B"],
                       input=q, capture_output=True, text=True, check=True)
    return [l.split("\t") for l in r.stdout.splitlines() if l]

def b64(s):
    return base64.b64encode(s.encode()).decode()

def fix(text):
    ci = json.loads(text)
    if ci.get("driver_volume_type") != "rbd":
        return None
    data = ci["data"] if isinstance(ci.get("data"), dict) else ci   # nova | cinder
    if "hosts" not in data or (data["hosts"] == NEW and data.get("ports") == PORTS):
        return None
    data["hosts"], data["ports"] = NEW, PORTS
    return json.dumps(ci)

for table in ("nova.block_device_mapping", "cinder.volume_attachment"):
    n = 0
    for rid, enc in sql(f"SELECT id, TO_BASE64(connection_info) FROM {table} "
                        "WHERE deleted=0 AND connection_info LIKE '%rbd%';"):
        old = base64.b64decode(enc.replace("\\n", "")).decode()
        new = fix(old)
        if new is None:
            continue
        if APPLY:  # khoá lạc quan: bản ghi vừa đổi thì bỏ qua, không ghi đè
            res = sql(f"UPDATE {table} SET connection_info=FROM_BASE64('{b64(new)}') "
                      f"WHERE id='{rid}' AND connection_info=FROM_BASE64('{b64(old)}'); SELECT ROW_COUNT();")
            if res[-1][0] != "1":
                print("SKIP", table, rid); continue
        n += 1
    print("APPLY" if APPLY else "DRY-RUN", table, n)
```

Script idempotent. Chạy lại một lần nữa sau khi cuốn chiếu xong, vì attachment tạo giữa chừng có thể vẫn mang IP cũ.

Kiểm trên 1 VM test trước: sửa BDM → hard reboot, stop/start → XML chỉ còn mon mới, guest boot bình thường.

### 4. Lớp (c): ghi lại XML lưu của libvirt

Chỉ `virsh define`, tức cấu hình cho lần khởi động sau. VM đang chạy không bị đụng, không downtime. Chạy trên từng compute:

```python
#!/usr/bin/env python3
# fix-libvirt-monhosts.py (rút gọn) — mặc định DRY-RUN, thêm --apply để ghi
import os, re, subprocess, sys

NEW = ["10.0.0.26", "10.0.0.27", "10.0.0.28", "10.0.0.29", "10.0.0.30"]
OLD = {"10.0.0.21", "10.0.0.22", "10.0.0.23", "10.0.0.24", "10.0.0.25"}
BACKUP = "/root/backup-monhost-xml"
APPLY = "--apply" in sys.argv
SRC = re.compile(r"(?P<open>[ \t]*<source protocol='rbd'[^>]*>\n)"
                 r"(?P<hosts>(?:[ \t]*<host [^>]*/>\n)+)(?P<close>[ \t]*</source>)")
HOST = re.compile(r"<host name='([^']+)' port='\d+'/>")

def virsh(*a, stdin=None):
    return subprocess.run(["docker", "exec", "-i", "nova_libvirt", "virsh", *a],
                          input=stdin, capture_output=True, text=True)

def sub(m):
    ips = HOST.findall(m["hosts"])
    if ips == NEW or not set(ips) <= OLD | set(NEW):   # đã đúng, hoặc có host lạ
        return m[0]
    ind = re.match(r"[ \t]*", m["hosts"])[0]
    return m["open"] + "".join(f"{ind}<host name='{h}' port='6789'/>\n" for h in NEW) + m["close"]

os.makedirs(BACKUP, mode=0o700, exist_ok=True)
for u in virsh("list", "--all", "--uuid").stdout.split():
    r = virsh("dumpxml", "--inactive", "--security-info", u)
    if r.returncode:
        print("LOI dumpxml", u); continue
    new = SRC.sub(sub, r.stdout)
    if new == r.stdout:
        continue
    if not APPLY:
        print("se sua", u); continue
    state = virsh("domstate", u).stdout.strip()
    if state not in ("running", "shut off"):
        print("SKIP", u, state); continue
    if state == "running":            # domjobinfo trên VM TẮT báo lỗi — chỉ kiểm VM chạy
        job = virsh("domjobinfo", u)
        if job.returncode or "None" not in job.stdout.strip().splitlines()[0]:
            print("SKIP dang co job", u); continue
    path = f"{BACKUP}/{u}.xml"
    if not os.path.exists(path):      # giữ bản GỐC, không ghi đè khi chạy lại
        with open(os.open(path, os.O_WRONLY | os.O_CREAT, 0o600), "w") as f:
            f.write(r.stdout)
    d = virsh("define", "/dev/stdin", stdin=new)
    print("da sua" if d.returncode == 0 else "LOI define", u)
```

- Trước mỗi node, loại các instance đang có `task_state` trong Nova DB, để không `define` đè lúc Nova đang thao tác:

```sql
SELECT uuid FROM nova.instances WHERE deleted=0 AND task_state IS NOT NULL;
```

- Config-drive trên RBD (`vms/<instance-uuid>_disk.config`) cũng là `<source protocol='rbd'>`, được thay cùng.
- XML **đang chạy** vẫn ghi mon cũ. Lúc đầu chúng tôi tưởng vô hại. **Sai**: nó làm live migrate fail, xem bước 5.
- Rollback một domain: `docker exec -i nova_libvirt virsh define /dev/stdin < /root/backup-monhost-xml/<instance-uuid>.xml`

Kết quả: 775 domain được `define`, 0 domain còn mon cũ trong XML lưu. Soft reboot VM test còn **17 giây**.

### 5. Lớp (d): đổi nóng config drive trong XML đang chạy

Config drive của Nova là `device='cdrom'`. Đổi đĩa CD trên VM đang chạy được, bằng `virsh update-device --live`: lắp lại **chính image đó** nhưng nguồn trỏ mon mới. Không phải reboot. Ổ volume không cần đụng, vì Nova tự làm mới nó khi migrate.

```python
#!/usr/bin/env python3
# fix-live-cdrom-monhosts.py (rút gọn) — chạy trên compute, mặc định DRY-RUN, thêm --apply để ghi
import subprocess, sys, time
import xml.etree.ElementTree as ET

NEW = ["10.0.0.26", "10.0.0.27", "10.0.0.28", "10.0.0.29", "10.0.0.30"]
APPLY = "--apply" in sys.argv
SKIP = set(open(sys.argv[2]).read().split()) if len(sys.argv) > 2 else set()   # uuid có task_state

def virsh(*a, stdin=None):
    return subprocess.run(["docker", "exec", "-i", "nova_libvirt", "virsh", *a],
                          input=stdin, capture_output=True, text=True)

def cdroms(xml):
    return [d for d in ET.fromstring(xml).findall("./devices/disk[@device='cdrom']")
            if (s := d.find("source[@protocol='rbd']")) is not None
            and s.get("name", "").endswith("_disk.config")]

def hosts(d):
    return [h.get("name") for h in d.findall("source/host")]

for u in virsh("list", "--uuid").stdout.split():
    if u in SKIP:
        continue
    for d in cdroms(virsh("dumpxml", u).stdout):
        if hosts(d) == NEW:
            continue
        if not APPLY:
            print("se sua", u); continue
        src = d.find("source")
        src.attrib.pop("index", None)
        for h in src.findall("host"):
            src.remove(h)
        for i, ip in enumerate(NEW):
            src.insert(i, ET.Element("host", {"name": ip, "port": "6789"}))
        new = ET.tostring(d, encoding="unicode")
        r = virsh("update-device", u, "/dev/stdin", "--live", stdin=new)
        for _ in range(6):            # guest khoá khay thường nhả TRỄ — chờ rồi lắp lại
            if r.returncode == 0 or "open tray" not in r.stderr:
                break
            time.sleep(10)
            r = virsh("update-device", u, "/dev/stdin", "--live", stdin=new)
        print("da sua" if r.returncode == 0 else "LOI " + r.stderr.strip(), u)
```

Đã thử trước trên 3 VM test:

| Guest | Kết quả |
|---|---|
| Debian 12 cloud | Đổi trong 1 s. Kernel cloud không có driver SATA nên guest không thấy CD-ROM |
| Ubuntu 24.04, config drive chưa mount | Đọc lại hash y hệt, dmesg sạch |
| Ubuntu 24.04, **đang mount** `/dev/sr0` | Vẫn đổi được, mount giữ nguyên. Xoá cache, đọc thẳng (`dd iflag=direct`) vẫn đúng |
| Windows Server 2019 (ổ `D:`) | Đổi 2 lần liên tiếp, `MediaLoaded=True`, hash không đổi, System log không có lỗi đĩa |

Sau khi đổi, live migrate cả 3 VM đều thành công, và XML ở đích có mon mới. Chúng tôi cũng tái hiện nguyên nhân bằng cách đổi CD sang danh sách mon đảo thứ tự rồi migrate: đích nhận đúng danh sách đảo đó, cả XML đang chạy lẫn XML lưu.

Khi chạy thật trên khoảng 590 VM:

- ⚠️ **Guest đang khoá khay có thể nhả trễ.** libvirt báo `timed out waiting to open tray`, vài giây sau guest mới mở khay. Kết quả là **khay mở, guest mất config drive** (gặp 4 VM). Khay đã mở và không khoá thì lắp lại được ngay. Vì vậy script phải tự chờ rồi lắp lại như trên. Kiểm tra sau khi chạy:

```bash
docker exec nova_libvirt virsh qemu-monitor-command <instance-name> --hmp 'info block' | grep -A3 disk.config
#   Removable device: locked, tray closed   ← đúng
#   Removable device: not locked, tray open ← guest đang không có config drive, chạy lại script
```

- Có guest không bao giờ nhả khay (gặp 1 VM, không có guest agent). VM vẫn chạy bình thường với nguồn cũ, chỉ có live migrate là fail. Cách duy nhất là hard reboot khi có cửa sổ.
- Bỏ qua VM đang có `task_state`, giống bước 4. Chạy 2 lượt để bắt các VM bị bỏ qua.

Kết quả: còn 2/770 VM sau 2 lượt. Hard reboot nốt 2 VM đó (1 VM kẹt sau lần migrate fail, 1 VM không nhả khay) ⇒ **0/770**.

### 6. Gỡ mon cũ cuối cùng

Chỉ làm khi các phép kiểm ở lớp (a), (b), (c), (d) đều ra 0.

```bash
ceph orch apply mon --placement="compute06 compute07 compute08 compute09 compute10"
```

Sau đó: start/stop một VM test, soft reboot nó, attach một volume, live migrate một VM có config drive.

## Phòng tránh / bài học

- Đổi mon là thay đổi **4 lớp**: `ceph.conf` · BDM + `volume_attachment` · XML lưu libvirt · XML đang chạy (config drive).
- Test đủ cả **soft reboot**, hard reboot, stop/start, **live migrate VM có config drive**. Chúng tôi sót lớp (c) một ngày, rồi sót lớp (d) thêm một ngày nữa, lần nào cũng vì chỉ test các thao tác đã nghĩ tới.
- Đừng ghi "vô hại" cho trạng thái còn sai nếu chưa đi hết các đường code đọc nó. "XML đang chạy còn mon cũ là vô hại" đúng với reboot, sai với migrate.
- Gỡ label `_admin` có thể xoá keyring admin và đẩy HA tới sát ngưỡng fence.
- Mỗi lần mon bầu lại có thể gây một nhịp timeout ở probe RBD của HA trên vài node. Đổi từng mon một.
