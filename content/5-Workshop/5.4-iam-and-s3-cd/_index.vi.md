---
title: "Thiết lập IAM Roles và S3 Artifact Bucket"
date: 2026-11-29
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
aliases:
  - /5-workshop/5.9-iam-and-s3-cd/
  - /vi/5-workshop/5.9-iam-and-s3-cd/
---

Trong phần này, chúng ta thiết lập nền tảng bảo mật không dùng cổng SSH và không dùng Access Key dài hạn cho vận hành & CI/CD: gồm **3 IAM Role** (`aem-*`) theo chuẩn **Least Privilege / GitHub OIDC** và **S3 Artifact Bucket riêng tư** (`aem-dev-backend-artifacts-9d07a0f131`) kèm Lifecycle 30 ngày.

---

## 1. Thiết lập 3 IAM Role và Permissions Policy

### Cấu hình 3 IAM Role không dùng Access Key dài hạn (`aem-*` — 3 matches)

Mở **AWS IAM → Roles** và lọc theo tiền tố `aem-` để kiểm tra đầy đủ **3 IAM Role** của dự án:

1. `aem-exammaker-ec2-role` *(Trusted entity: `AWS Service: ec2`)*:
   - Gắn `AmazonSSMManagedInstanceCore` để quản trị máy chủ qua **SSM Session Manager**, không cần mở cổng SSH 22.
   - Inline Policy theo Least Privilege: chỉ cho phép gọi Amazon SQS (`exammaker-dev-ai-jobs`), hai model Amazon Bedrock (`Claude Haiku 4.5` và `Claude Sonnet 4.6`), Cognito, đọc SSM Parameter Store dưới `/exammaker/dev/*` và tải artifact từ S3.
2. `aem-github-backend-deploy-role` *(Trusted entity: `OIDC token.actions.githubusercontent.com`)*:
   - Trust Policy khóa vào nhánh `main` của GitHub repository để upload backend artifact lên S3 và kích hoạt deploy qua **SSM Run Command**.
3. `aem-github-frontend-deploy-role` *(Trusted entity: `OIDC token.actions.githubusercontent.com`)*:
   - Trust Policy khóa vào nhánh `main` để đồng bộ Next.js Static Export lên Frontend S3 Bucket và tạo CloudFront invalidation.

<img src="/fcj-workshop-template/images/5-Workshop/5.9-iam-and-s3-cd/18.png" alt="Kiểm tra 3 IAM Role aem trên AWS IAM">

## 2. Khởi tạo S3 Artifact Bucket riêng tư

### Bước 1: Tạo S3 Bucket lưu trữ backend release artifact

1. Mở **Amazon S3 → Create bucket**.
2. Cấu hình:
   - **AWS Region:** `Asia Pacific (Singapore) ap-southeast-1`
   - **Bucket type:** `General purpose` · **Namespace:** `Global namespace`
   - **Bucket name:** `aem-dev-backend-artifacts-9d07a0f131`

<img src="/fcj-workshop-template/images/5-Workshop/5.9-iam-and-s3-cd/19.png" alt="Tạo S3 artifact bucket riêng tư tại ap-southeast-1">

### Bước 2: Bật Block All Public Access, SSE-S3 và Lifecycle 30 ngày

- **Object Ownership:** `ACLs disabled (recommended)` (`Bucket owner enforced`).
- **Block Public Access:** bật `Block all public access = Enabled` để bucket riêng tư hoàn toàn.
- **Default encryption:** `SSE-S3 (AES-256)` (**$0**).
- **Lifecycle rule:** tự động xóa artifact build cũ sau `30 days` để tránh tích lũy dung lượng không cần thiết.

<img src="/fcj-workshop-template/images/5-Workshop/5.9-iam-and-s3-cd/19.2.png" alt="Cấu hình ACLs disabled, Block all public access và SSE-S3">

## 3. Kiểm chứng bằng AWS CLI

```bash
# Chạy script nghiệm thu tự động cho 3 IAM Role và S3 Artifact Bucket
./infra/deploy/verify-backend-cd.sh

# Hoặc liệt kê các IAM Role của project với tiền tố aem-
aws iam list-roles --query 'Roles[?starts_with(RoleName, `aem-`)].RoleName'
```

> **Tip — Không dùng credential dài hạn và không mở SSH port 22:**
>
> - Quản trị server chỉ dùng **SSM Session Manager** (`AmazonSSMManagedInstanceCore`), giữ port 22 ở trạng thái đóng.
> - GitHub Actions CI/CD xác thực qua **OIDC Federation**, giới hạn nghiêm ngặt ở nhánh `main`, loại bỏ hoàn toàn AWS Access Key tĩnh.
