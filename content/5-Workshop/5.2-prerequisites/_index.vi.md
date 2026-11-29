---
title: "Điều kiện tiên quyết"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# ĐIỀU KIỆN TIÊN QUYẾT

Trước khi provision từng dịch vụ AWS trong các mục `5.3` → `5.9`, hãy kiểm tra tài khoản, network nền, quyền IAM và công cụ cần thiết.

## 1. AWS Account, Region và quyền IAM

- **AWS Account:** Tài khoản AWS đang hoạt động, có theo dõi budget riêng cho dự án (`$200.00/Quarterly ceiling`).
- **Target AWS Region:** `ap-southeast-1` (Asia Pacific — Singapore), giúp giảm độ trễ thấp nhất cho người dùng tại Việt Nam.
- **Deployment Permissions:** IAM User/Role có quyền cần thiết cho Cognito, RDS, SQS, SSM, CloudWatch, SNS, Budgets, IAM, S3, EC2 và Bedrock. **Không dùng AWS Root Account cho thao tác hằng ngày.**
- **Amazon Bedrock Model Access:** Đã bật quyền cho 2 inference profile trên **Amazon Bedrock**:
  - `global.anthropic.claude-haiku-4-5-20251001-v1:0` (model tiết kiệm cho dev/test)
  - `global.anthropic.claude-sonnet-4-6` (model độ chính xác cao cho live demo)

## 2. Baseline VPC và Compute Infrastructure

Đảm bảo các tài nguyên network nền tồn tại ở `ap-southeast-1`:

- **VPC:** `aem-demo-vpc` với CIDR `10.20.0.0/16` (3 subnet ở 3 AZ, 0 NAT Gateway, 0 Load Balancer).
- **Private Subnets (cho RDS):**
  - `aem-private-a` (`ap-southeast-1b`, CIDR `10.20.11.0/24`)
  - `aem-private-b` (`ap-southeast-1c`, CIDR `10.20.12.0/24`)
- **Security Groups:**
  - `aem-rds-sg`: chỉ cho phép inbound TCP `5432` từ backend EC2 Security Group.
  - **EC2 Security Group:** chỉ mở các đường HTTP/HTTPS cần thiết. Port SSH `22` đóng vì quản trị bằng SSM Session Manager.
- **Compute:** Instance `aem-exammaker-ec2` (`t4g.small`, ARM64, root volume `30 GiB gp3`) gắn với Elastic IP `aem-exammaker-eip`. Public IP được ẩn trong repository công khai.

![Kiến trúc AWS và các tài nguyên nền của AI Exam Maker](/fcj-workshop-template/images/5-Workshop/5.1-Workshop-overview/Architectural.jpg)

*Hình 1. Kiến trúc dự án làm cơ sở cho các điều kiện VPC, EC2, RDS, IAM và ứng dụng.*

## 3. CLI và công cụ phát triển local

Cài và kiểm tra các công cụ sau, hoặc dùng AWS CloudShell:

```bash
# Kiểm tra AWS CLI v2 và identity đang dùng
aws --version
aws sts get-caller-identity

# Kiểm tra Git, .NET 10 SDK (Backend) và Node.js (Next.js Frontend)
git --version
dotnet --version
node -v
```

> **Info**  
> Cấu hình `aws configure` (hoặc `aws login` / SSO) với Region mặc định `ap-southeast-1` và output format `json` trước khi chạy script kiểm tra như `./infra/*/verify-*.sh`. Không commit credential hoặc để credential xuất hiện trong ảnh.

## Checklist minh chứng

- [ ] Đã kiểm tra AWS Account budget và Region.
- [ ] Đã kiểm tra Bedrock access cho cả hai inference profile.
- [ ] Đã kiểm tra VPC, private subnet, security group, EC2 và RDS.
- [ ] Đã kiểm tra version AWS CLI, Git, .NET và Node.js.
- [ ] Đã chụp và che thông tin nhạy cảm trong ảnh VPC/compute nếu cần.
