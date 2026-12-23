# Node Cascade Lake vào cụm Broadwell ⇒ không live-migrate được cả hai chiều (do TSX bị tắt)

> **Môi trường:** OpenStack 2025.1 · libvirt/QEMU · Ubuntu 24.04 · `cpu_mode` mặc định `host-model` · **Mức độ:** cao · **Gặp lần đầu:** 10/2026

## Triệu chứng

- VM sinh trên node mới (Xeon Gold 5218) live-migrate đi: `No valid host was found`, dù đích còn nhiều RAM.
- Chiều ngược lại: `virsh hypervisor-cpu-compare` CPU XML của VM thật → **incompatible**.

## Nguyên nhân gốc

Linux **tắt TSX mặc định** trên Gold 5218 (TAA). `host-model` thành `Cascadelake-Server-noTSX`, còn `Broadwell-IBRS` (có `hle`/`rtm`) là `usable=no`. Các node cũ chạy TSX bật. Node mới thành ốc đảo: chỉ evacuate rebuild mới qua được.

## Cách kiểm tra (trước khi enable node mới)

```bash
lscpu | grep -i -E "model name|tsx"
cat /sys/devices/system/cpu/vulnerabilities/tsx_async_abort
docker exec nova_libvirt virsh domcapabilities | grep -E "Broadwell|host-model" -A2
docker exec nova_libvirt virsh hypervisor-cpu-compare <cpu-xml-cua-mot-vm-that>
```

## Cách sửa

1. Thêm `tsx=on` vào `GRUB_CMDLINE_LINUX`, `update-grub`, reboot.
2. Ghim CPU model của cụm cũ cho node mới, `/etc/kolla/config/nova/<hostname>/nova.conf`:

```ini
[libvirt]
cpu_mode = custom
cpu_models = Broadwell-IBRS
```

```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags nova --limit <hostname>
```

Chỉ VM tạo mới hoặc stop/start sau đó nhận model mới; live-migrate **không** đổi model.

`tsx=on` là đánh đổi bảo mật (TAA chuyển sang mitigation "Clear CPU buffers"): hãy cân nhắc theo chính sách của bạn.

Vì sao không chọn cách khác:

- Ghim `Broadwell-noTSX-IBRS`: VM cũ (có TSX) vẫn không vào được node mới.
- `host-passthrough`: chỉ migrate được giữa CPU giống hệt, phải chia host aggregate theo đời CPU.

## Phòng tránh / bài học

Kiểm CPU model và thử live-migrate hai chiều bằng VM test **trước** khi enable nova-compute. Làm lúc node còn trống thì khỏi phải dời VM.
