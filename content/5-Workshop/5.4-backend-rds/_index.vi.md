---
draft: true
title: "Backend và RDS"
date: 2026-11-29
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

# Backend API và PostgreSQL trên RDS

## Trách nhiệm của backend

Backend là ranh giới tin cậy của các thao tác nghiệp vụ. Backend kiểm tra request đã xác thực, kiểm tra quyền ứng dụng, áp dụng business rule, đọc/ghi PostgreSQL và tạo AI job khi người dùng yêu cầu sinh câu hỏi.

> **Vị trí chờ ảnh — `5.4-01-ec2-running.png`**  
> Chụp EC2 ở trạng thái Running và chỉ để các thông tin instance cần thiết.

## Môi trường chạy trên EC2

API và worker chạy trên EC2 trong môi trường demo hiện tại. Systems Manager được ưu tiên cho việc quản trị để nhóm không phải mở SSH không cần thiết. Instance profile cung cấp quyền AWS tạm thời cho phần mềm đang chạy.

Layout của service cần được ghi rõ: API process, worker process, Nginx fallback, thư mục release và log. Không đưa private IP hoặc connection string lên báo cáo.

## Lớp dữ liệu RDS PostgreSQL

RDS lưu user, permission, môn học, câu hỏi, đề thi, AI job và audit data. API dùng database làm trạng thái bền vững; queue không phải nguồn quyết định cuối cùng job đã thành công hay chưa.

## Migration và an toàn snapshot

Schema migration phải được xem là rủi ro deploy. Trước migration thay đổi table hoặc column, hãy tạo manual RDS snapshot và chờ trạng thái chuyển sang `Available`. Tên snapshot nên có mục đích và ngày, ví dụ `before-backend-deploy-YYYYMMDD`.

Không xóa snapshot ngay sau deploy. Chỉ giữ/xóa theo quyết định của nhóm sau khi đã xác nhận release và migration hoạt động ổn định.

> **Vị trí chờ ảnh — `5.4-02-rds-available.png`**  
> Chụp RDS PostgreSQL ở trạng thái Available.

> **Vị trí chờ ảnh — `5.4-03-rds-manual-snapshot.png`**  
> Chụp trang Manual snapshots có snapshot đã hoàn thành. Che account hoặc network identifier không cần thiết.

## Danh sách bằng chứng cần chụp

- [ ] EC2 đang Running.
- [ ] Node trên Systems Manager đang Online.
- [ ] RDS PostgreSQL đang Available.
- [ ] Manual snapshot hoàn tất trước deployment có thay đổi schema.
- [ ] Không hiển thị password, connection string, private key hoặc secret value.
