---
title: "Workshop: Triển khai Hạ tầng AWS cho Hệ thống AI Exam Maker"
menuTitle: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

#### Tổng quan

Trong bài Workshop này, chúng ta thiết kế, triển khai, kiểm thử và dọn dẹp trọn vẹn hạ tầng đám mây trên **AWS (`ap-southeast-1` — Singapore)** cho nền tảng tạo và quản lý ngân hàng câu hỏi / đề thi tự động bằng AI (**AI Exam Maker**), tuân thủ **AWS Well-Architected Framework** (bảo mật quyền tối thiểu _Least Privilege_, không dùng NAT Gateway, không mở cổng SSH 22, không dùng Access Key dài hạn trên máy chủ EC2 và pipeline CI/CD) trong trần ngân sách **$200.00/Quý**.

Toàn bộ các mục thực hành từ **`5.3` đến `5.12`** đã được gộp bỏ trùng lặp và sắp xếp theo đúng **trình tự phụ thuộc kỹ thuật trên AWS** (từ lớp mạng nền móng VPC/Security Groups, phân quyền IAM/OIDC/S3, cơ sở dữ liệu RDS, hàng đợi SQS, định danh Cognito, cấu hình SSM Parameter Store, máy chủ EC2/SSM Runtime, phân phối Domain HTTPS & CI/CD, đến giám sát CloudWatch/SNS và kiểm soát ngân sách AWS Budgets).

#### Sơ đồ Kiến trúc AWS Tổng thể (AWS Architecture Diagram)

![Sơ đồ kiến trúc AWS của AI Exam Maker đánh số 1–16: Cognito, Nginx, API & Worker trên EC2, SQS, Bedrock, RDS PostgreSQL, Parameter Store, CloudWatch và CI/CD qua S3 & SSM]({{< relurl "images/workshop-evidence/5.1-workshop-overview/01-ai-exam-maker-aws-architecture-numbered-116-cognito-nginx-api-and-worker.png" >}})

*Hình 1. Sơ đồ kiến trúc AWS tổng thể của AI Exam Maker (đánh số 1–16) triển khai tại ap-southeast-1 (Singapore), kết hợp Next.js, .NET 10 API & Worker, SQS, Bedrock, RDS PostgreSQL và CI/CD qua GitHub OIDC & SSM.*

#### Cấu trúc nội dung Workshop (chuẩn FCAJ)

1. [5.1. Tổng quan, Kiến trúc & Chi phí (Overview, Architecture & Cost)](5.1-workshop-overview/)
2. [5.2. Điều kiện tiên quyết (Prerequisites)](5.2-prerequisites/)
3. [5.3. Thiết lập Mạng nền tảng VPC, Subnets, Route Tables & Security Groups](5.3-foundation-network/)
4. [5.4. Thiết lập IAM Roles, GitHub OIDC & S3 Artifact Buckets](5.4-iam-and-s3/)
5. [5.5. Thiết lập Cơ sở dữ liệu Amazon RDS PostgreSQL 16](5.5-rds-postgresql/)
6. [5.6. Thiết lập Hàng đợi Amazon SQS & Dead-Letter Queue](5.6-sqs-and-dlq/)
7. [5.7. Thiết lập Định danh Amazon Cognito, SPA PKCE & Phân quyền RBAC](5.7-cognito/)
8. [5.8. Quản trị Cấu hình Tập trung với SSM Parameter Store](5.8-ssm-parameter-store/)
9. [5.9. Thiết lập Máy chủ EC2, EBS, Elastic IP & SSM Runtime](5.9-ec2-ssm-runtime/)
10. [5.10. Kiến trúc Phân phối Domain HTTPS (Nginx) & Pipeline CI/CD](5.10-domain-and-cicd/)
11. [5.11. Thiết lập Cảnh báo Amazon SNS & Giám sát CloudWatch](5.11-cloudwatch-and-sns/)
12. [5.12. Kiểm soát Chi phí với AWS Budgets (\$200/Quý)](5.12-aws-budgets/)
13. [5.13. Kiểm thử, Đo lường & Minh chứng Vận hành (Testing, Validation & Operational Evidence)](5.13-operational-evidence/)
14. [5.14. Dọn dẹp tài nguyên (Clean up)](5.14-cleanup/)

Nội dung Workshop được sử dụng lại với sự cho phép từ [Workshop của Trần Gia Bảo](https://trangiabao2005.github.io/AWS-Workshop/5-workshop/), bản nguồn `e6cb406`.
