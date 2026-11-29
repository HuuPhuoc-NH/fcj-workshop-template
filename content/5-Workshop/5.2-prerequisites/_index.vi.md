---
title: "Điều kiện tiên quyết"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# ĐIỀU KIỆN TIÊN QUYẾT

Trước khi tạo từng dịch vụ AWS trong các mục **5.3 → 5.9**, hãy kiểm tra tài khoản, network nền, quyền IAM và các công cụ local đã sẵn sàng.

## 1. AWS Account, Region và quyền IAM

- **AWS Account:** Tài khoản AWS đang hoạt động, có budget riêng cho dự án và có cảnh báo chi phí.
- **Target AWS Region:** `ap-southeast-1` (Asia Pacific — Singapore), phù hợp với người dùng của nhóm tại Việt Nam.
- **Deployment Permissions:** IAM user hoặc role có quyền tối thiểu cần thiết cho Cognito, RDS, SQS, SSM, CloudWatch, SNS, Budgets, IAM, S3, EC2 và Bedrock. Không dùng AWS Root Account cho thao tác hằng ngày.
- **Amazon Bedrock Model Access:** Xác nhận model hoặc inference profile được nhóm phê duyệt đã được bật ở Region cần dùng trước khi test sinh câu hỏi. Model ID phải khớp cấu hình backend.
- **GitHub OIDC:** Repository phải được frontend/backend deployment role trust. Trust policy phải giới hạn repository, branch và workflow.

> **Info**  
> Repository này public. Không đưa account ID, access key, password, client secret, connection string, public IP hoặc full ARN chưa che vào ảnh hay Markdown.

## 2. Baseline VPC và Compute Infrastructure

Kiểm tra các tài nguyên network nền tại `ap-southeast-1`:

- **VPC:** VPC của dự án với CIDR và route table đã được duyệt.
- **Private subnet:** Subnet dành cho RDS và các resource không nên truy cập trực tiếp từ Internet.
- **Public application subnet:** Subnet cho EC2 demo, Elastic IP, Nginx, frontend fallback, API và worker.
- **RDS security group:** Chỉ cho phép PostgreSQL TCP `5432` từ backend EC2 security group.
- **EC2 security group:** Chỉ mở các đường HTTP/HTTPS cần thiết. Port SSH `22` nên đóng khi quản trị bằng Systems Manager Session Manager.
- **Compute:** EC2 đang chạy, có instance profile và đã đăng ký Online Managed Node trên Systems Manager.
- **Database:** RDS PostgreSQL đang Available và truy cập được từ backend path.

> **Vị trí chờ ảnh — `5.2-01-region-and-resources.png`**  
> Chụp Region cùng các resource VPC/EC2/RDS chính. Che account ID, public IP, private hostname và full ARN.

## 3. CLI và công cụ phát triển local

Cài và kiểm tra các công cụ sau, hoặc dùng AWS CloudShell:

```bash
# Kiểm tra AWS CLI v2 và identity đang dùng
aws --version
aws sts get-caller-identity

# Kiểm tra Git, .NET 10 SDK và Node.js của dự án
git --version
dotnet --version
node --version
```

> **Info**  
> Cấu hình AWS CLI bằng profile không phải root hoặc dùng IAM Identity Center/SSO. Region mặc định nên là `ap-southeast-1`. Không dán access key vào Workshop, ảnh terminal, GitHub hoặc source code.

## 4. Repository và checklist minh chứng

- [ ] Repository GitHub được team truy cập.
- [ ] Frontend/backend workflow tồn tại và dùng đúng tên variable.
- [ ] Cognito, RDS, SQS, SSM, CloudWatch, SNS, S3, EC2, IAM và Bedrock ở đúng Region hoặc đã có quyết định cross-Region rõ ràng.
- [ ] EC2 đang Running và Systems Manager đang Online.
- [ ] RDS đang Available.
- [ ] Ảnh kiến trúc dự án đã sẵn sàng cho mục 5.1.
- [ ] Tất cả ảnh minh chứng đã được che thông tin nhạy cảm trước khi upload.
