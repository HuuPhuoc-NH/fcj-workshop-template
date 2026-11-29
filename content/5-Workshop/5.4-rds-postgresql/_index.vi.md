---
title: "Thiết lập Amazon RDS PostgreSQL 16"
date: 2026-11-29
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

# Thiết lập Amazon RDS PostgreSQL 16

RDS PostgreSQL lưu user, permission, danh mục, câu hỏi, đề thi, AI job và audit log. Database là nguồn trạng thái nghiệp vụ bền vững cho API và worker.

API và worker truy cập RDS thông qua security-group path phù hợp. Credential và connection string phải nằm trong cấu hình được quản lý, không đưa vào báo cáo.

Trước migration thay đổi schema, tạo manual snapshot và chờ trạng thái `Available`. Giữ snapshot cho đến khi nhóm xác nhận deploy ổn định.

> **Vị trí chờ ảnh — `5.4-01-rds-available.png`**  
> Chụp trạng thái database.

> **Vị trí chờ ảnh — `5.4-02-rds-snapshot.png`**  
> Chụp manual snapshot đã hoàn tất.
