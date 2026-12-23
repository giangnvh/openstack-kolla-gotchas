# Đóng góp

Mỗi bài là một lỗi, một file Markdown trong thư mục chủ đề (`ceph/`, `ha/`, `nova-cinder/`, `network/`, `kolla/`,
`monitoring/`, `os/`, `quota/`, `kolla-bugs/`). Tên file tiếng Việt không dấu, kebab-case.

## Mẫu bài

```
# <Triệu chứng ⇒ nguyên nhân, ngắn>

> **Môi trường:** … · **Mức độ:** cao/trung bình/thấp · **Gặp lần đầu:** MM/YYYY

## Triệu chứng
## Nguyên nhân gốc
## Cách kiểm tra
## Cách sửa
## Phòng tránh / bài học
## Tham khảo
```

## Trước khi gửi

- Chỉ viết điều đã kiểm chứng; ghi rõ chỗ nào là suy luận.
- **Xoá thông tin nội bộ**: IP thật, hostname, tên công ty/khách hàng, UUID, mật khẩu, token, URL nội bộ.
  Dùng dải ví dụ: `10.0.0.0/24` (quản trị), `203.0.113.0/24` (public), `192.0.2.0/24` (BMC), `198.51.100.0/24` (VM).
- Lệnh có thể làm gián đoạn dịch vụ phải ghi cảnh báo và cách quay lại.
