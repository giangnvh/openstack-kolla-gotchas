# Build image hacluster riêng ⇒ container fail `sudo: a password is required`

> **Môi trường:** Kolla 2025.1 · image `hacluster-pacemaker` tự build (thêm fence-agents, ssh, virsh, rbd) · **Mức độ:** trung bình · **Gặp lần đầu:** 05/2026

## Triệu chứng

Container pacemaker restart liên tục với `sudo: a password is required`.

## Nguyên nhân gốc

- `apt install sudo` trong Dockerfile ghi đè `/etc/sudoers`, mất luật NOPASSWD của Kolla.
- Đặt `USER hacluster` ở cuối Dockerfile: image Kolla chạy entrypoint bằng root, đổi user làm `kolla_set_configs` fail.

## Cách sửa

- Không cài lại `sudo`.
- Không thêm `USER` ở cuối Dockerfile.
- Build với `--network=host` nếu môi trường không có bridge network.
- Đổi image tag thì reconfigure trong `maintenance-mode`.

```bash
docker build --network=host -t <registry>/openstack/hacluster-pacemaker:<tag> -f Dockerfile.pacemaker .
```

## Phòng tránh / bài học

Image custom tốt hơn bind-mount thư viện từ host: bind-mount dễ gãy khi host `apt upgrade` đổi ABI.
