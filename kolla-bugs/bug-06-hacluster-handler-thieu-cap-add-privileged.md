# Override `privileged`/`cap_add` cho Pacemaker không ăn ⇒ handler hacluster không truyền hai tham số này

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 2025.1/21.x · Ubuntu 24.04 · image `quay.io/openstack.kolla/*:2025.1-ubuntu-noble` · **Mức độ:** trung bình · **Gặp lần đầu:** 05/2026

**Trạng thái upstream:** nguồn chưa ghi nhận đã fix ở 2025.1; cần patch local. Kiểm `handlers/main.yml` trước khi vá.

## Triệu chứng
Override trong `globals.yml`:
```yaml
hacluster-pacemaker:
  privileged: true
  cap_add: [SYS_RAWIO, WAKE_ALARM]
```
`reconfigure` chạy `failed=0`, container được tạo lại, nhưng vẫn `Privileged=false CapAdd=[]`. SBD daemon không mở được thiết bị (`Operation not permitted`).

## Nguyên nhân gốc
Trong `roles/hacluster/handlers/main.yml`, chỉ handler corosync có `cap_add`. Handler pacemaker và pacemaker-remote không truyền `cap_add` lẫn `privileged`.

## Cách kiểm tra
```bash
docker inspect hacluster_pacemaker --format 'Privileged={{.HostConfig.Privileged}} CapAdd={{.HostConfig.CapAdd}}'
```

## Cách sửa
Thêm vào **cả hai** handler (sau `ipc_mode:`, trước `dimensions:`):
```diff
     ipc_mode: "{{ service.ipc_mode }}"
+    cap_add: "{{ service.cap_add | default([]) }}"
+    privileged: "{{ service.privileged | default(False) }}"
     dimensions: "{{ service.dimensions }}"
```
Rồi `kolla-ansible reconfigure --tags hacluster`. Recreate container hacluster làm remote node flap: bật `maintenance-mode=true` trước, và kiểm `stonith-enabled` sau khi chạy.

## Tham khảo
- https://opendev.org/openstack/kolla-ansible/src/branch/stable/2025.1/ansible/roles/hacluster/handlers/main.yml
