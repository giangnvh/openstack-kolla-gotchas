# Bật `enable_prometheus_libvirt_exporter` với image ngoài Kolla ⇒ reconfigure fail exit 127

> **Môi trường:** Kolla-Ansible 21.x · libvirt-exporter fork ngoài Kolla · **Mức độ:** trung bình · **Gặp lần đầu:** 2026

## Triệu chứng

Task `service-check-containers : prometheus | Check containers` fail trên mọi compute:

```
OCI runtime exec failed: exec: "/usr/local/bin/kolla_set_configs": stat ... no such file or directory
```

Từ đó mọi lần reconfigure/upgrade prometheus đều hỏng.

## Nguyên nhân gốc

Kolla so config bằng `docker exec <container> kolla_set_configs --check`. Image ngoài không có binary này. Chúng tôi đổi image (`prometheus_libvirt_exporter_image`) để có số byte thật của đĩa RBD, mà exporter mặc định không cung cấp.

## Cách sửa

Để `enable_prometheus_libvirt_exporter: "no"`, tự chạy container, và khai scrape bằng file custom `/etc/kolla/config/prometheus/prometheus.yml.d/libvirt.yml`:

```yaml
scrape_configs:
  - job_name: libvirt_exporter
    static_configs:
      - targets: ['10.0.0.21:9177', '10.0.0.22:9177']
```

```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags prometheus
```

Service bị disable thì Kolla bỏ qua, không xoá container.

## Phòng tránh / bài học

Đừng thay image của service Kolla quản bằng image không theo chuẩn Kolla. Node mới thì nhớ tạo container exporter bằng tay.
