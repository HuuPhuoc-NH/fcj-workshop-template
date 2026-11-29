---
title: "Điều kiện tiên quyết"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# Điều kiện tiên quyết và phạm vi môi trường

## Region và tài khoản

Các tài nguyên AWS hiện tại nằm ở `ap-southeast-1` (Asia Pacific — Singapore). Trước khi chụp minh chứng, hãy kiểm tra Region trên thanh đầu của AWS Console để tránh ghi nhầm sang môi trường khác.

> **Vị trí chờ ảnh — `5.2-01-region-and-account.png`**  
> Chụp phần header của AWS Console có Region Singapore. Che account number nếu ảnh hiển thị thông tin này.

## Các tài nguyên cần có

- VPC cùng subnet và security group.
- EC2 chạy backend API và worker.
- Systems Manager Fleet Manager hoặc Session Manager để truy cập EC2.
- RDS PostgreSQL.
- S3 bucket cho frontend release và backend artifact.
- Cognito User Pool và App Client.
- IAM role cho EC2 và GitHub Actions OIDC.
- SSM Parameter Store hoặc nguồn cấu hình runtime được quản lý.
- SQS queue cho AI job bất đồng bộ khi worker được bật.
- CloudWatch log, metric và alarm; SNS có thể gửi thông báo alarm.

## Điều kiện về repository và deploy

Source code được lưu trong GitHub. GitHub Actions build frontend, backend và dùng repository variables cho các cấu hình không nhạy cảm. Giá trị nhạy cảm phải nằm trong secret hoặc hệ thống cấu hình được quản lý, không được commit vào Markdown hay source code.

Deployment role phải trust GitHub OIDC provider với điều kiện giới hạn repository, branch và workflow. EC2 phải có instance profile chỉ chứa các quyền AWS cần thiết cho ứng dụng đang chạy.

## Quy tắc an toàn khi chụp minh chứng

1. Không để lộ password, access key, client secret, token, connection string hoặc secret value.
2. Che account ID, email, public IP và full ARN nếu ảnh không bắt buộc phải hiển thị.
3. Không stop, reboot, delete hoặc thay đổi resource dùng chung chỉ để chụp ảnh.
4. Ưu tiên các trang console chỉ đọc.
5. Thông tin nào không cần để chứng minh bước thực hiện thì crop hoặc che lại.

## Danh sách bằng chứng cần chụp

- [ ] Region Singapore hiển thị.
- [ ] EC2, RDS, S3, Cognito và Systems Manager có trong môi trường cần dùng.
- [ ] Tên repository và workflow hiển thị nhưng không có secret value.
- [ ] Không ảnh nào chứa credential hoặc cấu hình nhạy cảm.
