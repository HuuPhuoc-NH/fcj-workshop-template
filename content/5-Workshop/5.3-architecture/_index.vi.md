---
draft: true
title: "Kiến trúc hệ thống"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

# Kiến trúc hệ thống

## Tổng quan kiến trúc

Dự án được tổ chức thành lớp web công khai, lớp ứng dụng, lớp dữ liệu và lớp xử lý AI bất đồng bộ. Frontend được phân phối từ S3 qua CloudFront khi đường phân phối khả dụng. Trong phương án fallback hiện tại, release được phục vụ từ EC2 thông qua Nginx. Backend API và worker chạy trên EC2, còn RDS lưu trạng thái bền vững.

> **Vị trí chờ ảnh — `5.3-01-project-architecture.png`**  
> Chèn sơ đồ dự án `Architectural` vào đây. Sơ đồ nên thể hiện Cognito, S3/CloudFront hoặc fallback, EC2 API/worker, RDS PostgreSQL, SQS, Bedrock, CloudWatch/SNS, SSM và IAM/OIDC.

## Luồng request chính

1. Người dùng truy cập frontend qua HTTPS.
2. Frontend xác thực thông qua Cognito.
3. Frontend gửi access token kèm API request.
4. API trên EC2 kiểm tra token và kiểm tra quyền ứng dụng trong RDS.
5. Thao tác ngắn đọc hoặc cập nhật PostgreSQL trực tiếp.
6. Thao tác AI dài tạo job và gửi message vào SQS.
7. Worker lấy job, gọi Bedrock, kiểm tra kết quả rồi ghi vào RDS.
8. CloudWatch nhận log và metric từ ứng dụng và hạ tầng.

## Các thành phần chính

| Thành phần | Trách nhiệm |
| --- | --- |
| Cognito | Xác thực User Pool và cấp token |
| S3 | Lưu frontend release và backend artifact |
| CloudFront | Phân phối frontend công khai khi khả dụng |
| Nginx trên EC2 | Phương án frontend fallback khi CloudFront chưa dùng được |
| EC2 API | Xử lý nghiệp vụ đồng bộ |
| EC2 worker | Xử lý AI job chạy nền |
| RDS PostgreSQL | Lưu user, permission, câu hỏi, đề, job và audit data |
| SQS | Bàn giao bền vững giữa API và worker |
| Bedrock | Sinh câu hỏi nháp có hỗ trợ AI |
| CloudWatch/SNS | Log, metric, alarm và thông báo |
| SSM/Parameter Store | Quản trị có kiểm soát và cấu hình runtime |
| IAM/OIDC | Truy cập AWS theo quyền tối thiểu và trust cho GitHub |

## Ranh giới network và bảo mật

VPC và security group xác định resource nào được phép giao tiếp. Public entry point chỉ nên mở đúng đường web cần thiết. Database không nên mở rộng ra Internet; quyền truy cập nên giới hạn cho security group của ứng dụng và đường quản trị cần thiết.

EC2 dùng instance profile thay vì AWS key viết cứng. GitHub Actions dùng OIDC để assume các deployment role riêng cho frontend và backend. Cách này giảm rủi ro lộ credential và thể hiện rõ repository, branch, workflow nào được phép deploy.

## Danh sách bằng chứng cần chụp

- [ ] Sơ đồ kiến trúc cuối cùng.
- [ ] Mối quan hệ giữa EC2 và RDS.
- [ ] Bằng chứng VPC/subnet/security group đã che thông tin nhạy cảm.
- [ ] SQS và Bedrock được thể hiện trong sơ đồ hoặc ảnh liên quan.
- [ ] Không ảnh nào có password, token, access key hoặc full ARN không cần thiết.
