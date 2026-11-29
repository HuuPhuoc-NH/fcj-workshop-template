---
title: "Cấu hình SSM Parameter Store"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# Cấu hình SSM Parameter Store

Parameter Store giữ cấu hình runtime theo môi trường bên ngoài repository. Các giá trị có thể gồm database setting, queue URL, service endpoint và tham số deploy. Giá trị nhạy cảm phải dùng cơ chế secret mã hóa và không được hiển thị trong ảnh.

Systems Manager cũng là đường quản trị có kiểm soát để gửi command đến EC2. Frontend fallback có thể tải release từ S3, giải nén vào thư mục mới, trỏ symlink `current` và phục vụ qua Nginx.

> **Vị trí chờ ảnh — `5.6-01-parameters.png`**  
> Chụp tên parameter, che toàn bộ value.

> **Vị trí chờ ảnh — `5.6-02-ssm-command.png`**  
> Chụp SSM command thành công, crop output nhạy cảm.
