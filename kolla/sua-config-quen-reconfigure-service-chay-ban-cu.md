# Alert critical giả suốt 5 ngày ⇒ sửa file trong `/etc/kolla/config` mà quên `reconfigure`

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 21.x · Ubuntu 24.04 · Prometheus · **Mức độ:** trung bình · **Gặp lần đầu:** 09/2026

## Triệu chứng
Sau khi chuyển DC, `ICMPProbeFailure` severity critical kêu liên tục 5 ngày. Prometheus vẫn probe 3 IP cũ không còn tồn tại.

## Nguyên nhân gốc
`prometheus.yml.d/icmp.yml` đã sửa target nhưng không ai chạy `reconfigure`. File custom chỉ là **nguồn**; Prometheus đọc bản render `/etc/kolla/prometheus-server/prometheus.yml`.

## Cách kiểm tra
Xem bản đang thật sự chạy, đừng nhìn file custom:
```bash
ssh root@control03 'python3 -c "
import yaml; d=yaml.safe_load(open(\"/etc/kolla/prometheus-server/prometheus.yml\"))
print([(s[\"job_name\"], s.get(\"static_configs\")) for s in d[\"scrape_configs\"]])"'
```
So mtime: file render cũ hơn file custom nghĩa là chưa áp.

## Cách sửa
```bash
kolla-ansible reconfigure -i /etc/kolla/multinode --tags prometheus
```

## Phòng tránh / bài học
Sửa config phải đi kèm reconfigure và kiểm bản render. Alert critical kêu vì lý do sai là cách nhanh nhất khiến người trực bỏ qua alert thật.
