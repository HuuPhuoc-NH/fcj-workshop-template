---
title: "Cấu hình SSM Parameter Store"
date: 2026-11-29
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
aliases:
  - /5-workshop/5.6-ssm-parameter-store/
  - /vi/5-workshop/5.6-ssm-parameter-store/
---

Trong phần này, chúng ta tập trung **33 application parameter và operational secret** vào AWS Systems Manager Parameter Store ở **Standard tier ($0/tháng)**. Cách này loại bỏ secret hardcode trong source code và tránh sử dụng file `.env` dạng plaintext trên EC2.

---

## 1. Tạo Configuration Parameter

### Bước 1: Tạo parameter phân cấp dưới `/exammaker/dev/*`

1. Mở **AWS Systems Manager** → **Parameter Store** → **Create parameter**.
2. Tạo parameter mẫu `/exammaker/dev/Bedrock/ModelId` (được nạp tự động vào .NET 10 `IConfiguration` khi khởi động):

   - **Name:** `/exammaker/dev/Bedrock/ModelId`
   - **Description:** `Active Bedrock inference profile ID (Amazon Nova Lite APAC)`
   - **Tier:** `Standard` (tối đa 10.000 parameter, mỗi parameter ≤ 4 KB, $0)

<img src="/fcj-workshop-template/images/5-Workshop/5.6-ssm-parameter-store/sample-11.png" alt="Tạo parameter Bedrock ModelId ở Standard Tier">

### Bước 2: Chọn loại parameter (`String` / `SecureString`) và value

- **Type:** `String` (với giá trị nhạy cảm như DB credential, dùng `SecureString` mã hóa bằng KMS key mặc định `alias/aws/ssm`, chi phí $0).
- **Data type:** `text`
- **Value:** `apac.amazon.nova-lite-v1:0` (inference profile Amazon Nova Lite được team phê duyệt cho dev, demo và sinh câu hỏi tiếng Việt).

<img src="/fcj-workshop-template/images/5-Workshop/5.6-ssm-parameter-store/sample-11.2.png" alt="Cấu hình String và giá trị Amazon Nova Lite ModelId">

Bấm **Create parameter**.

---

## 2. Kiểm tra toàn bộ 33 parameter

### Xác nhận My parameters (33 parameter chia trên 2 namespace)

Xác nhận **33 parameter** đã được tạo đầy đủ:

- **31 application parameter** dưới `/exammaker/dev/*` (RDS connection, Cognito, SQS, Bedrock, AI quota và rate limit).
- **2 operational secret parameter** (`SecureString`) được cô lập dưới `/exammaker-ops/dev/*` để EC2 runtime role không đọc được credential DB quản trị.

Các parameter kiểm soát chi phí AI chính trong SSM:

- **AI Quotas** (`AiQuota`):
  - `JobsPerUserPerDay = 10` · `MaxQuestionsPerJob = 10`
  - `TokensPerUserPerDay = 100000` · `SystemTokensPerDay = 500000`
  - `MaxNoteLength = 1000` · `MaxAttempts = 3`
- **Rate Limiting** (`AiRateLimit`):
  - `PermitLimit = 5` request / `Window = 00:01:00` (1 phút)

<img src="/fcj-workshop-template/images/5-Workshop/5.6-ssm-parameter-store/sample-12.png" alt="Kiểm tra toàn bộ 33 parameter trong SSM Parameter Store">

---

## 3. Kiểm tra bằng AWS CLI

```bash
# Chạy script kiểm tra tự động cho toàn bộ 33 parameter
./infra/ssm/verify-ssm.sh

# Hoặc đếm parameter dưới namespace ứng dụng /exammaker/dev/
aws ssm get-parameters-by-path \
  --path "/exammaker/dev" \
  --recursive \
  --region ap-southeast-1 \
  --query 'length(Parameters)'
```

> **Mẹo — Thiết kế bảo mật Least Privilege**
>
> - Cô lập 2 DB secret quản trị dưới `/exammaker-ops/dev/*` giúp `aem-exammaker-ec2-role` chỉ đọc được `/exammaker/dev/*`, tránh lộ credential quản trị trong runtime.
> - Giữ toàn bộ parameter ở **Standard tier** và dùng KMS key mặc định `alias/aws/ssm` giúp chi phí quản lý cấu hình là $0/tháng.

