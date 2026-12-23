# Node mới pull cùng tag mà ra image khác cả cụm ⇒ tag `2025.1-ubuntu-noble` là tag trôi

> **Môi trường:** Kolla-Ansible 21.x · image từ quay.io · **Mức độ:** cao · **Gặp lần đầu:** 12/2026

## Triệu chứng

Không có. `pull` sạch, container `healthy`. Chỉ lộ khi so image ID: 15/15 image khác.

| | Node cũ (build 10/2026) | Node mới (build 12/2026) |
|---|---|---|
| nova | `31.3.2.dev3` | `31.3.2.dev7` |
| qemu | `...ubuntu1.18` | `...ubuntu1.20` |
| libvirt | `...ubuntu8.19` | `...ubuntu8.20` |

## Nguyên nhân gốc

Upstream build lại tag. Node mới chạy Nova/QEMU/libvirt mới hơn cả cụm. Live-migrate từ QEMU mới về cũ không được bảo đảm.

## Cách kiểm tra

```bash
for h in compute01 compute02; do
  ssh -n $h "docker images --format '{{.Repository}}:{{.Tag}} {{.ID}}'" | grep kolla | sort > /tmp/img-$h
done
diff /tmp/img-compute01 /tmp/img-compute02 && echo KHOP
```

## Cách sửa (trước khi `deploy`)

```bash
ssh -n compute01 "docker save $(cut -d' ' -f1 /tmp/img-compute01 | tr '\n' ' ')" | ssh compute02 docker load
```

Sau đó xoá image mới vừa pull theo **đúng ID** (chỉ khi đã thành `<none>`). `kolla-ansible deploy` không pull lại khi image đã có trên node. Nếu đã deploy rồi thì phải recreate container.

## Phòng tránh / bài học

Đẩy bộ image đang chạy lên registry riêng với tag cố định, đặt `docker_registry` và `openstack_tag` tương ứng. Upgrade phải có chủ đích cho cả cụm, không "lén" qua một lần join.
