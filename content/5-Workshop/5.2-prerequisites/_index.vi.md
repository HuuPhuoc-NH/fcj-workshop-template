---
title : "Điều kiện tiên quyết"
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
aliases:
  - "/vi/5-workshop/5.2-section/"
---

Trước khi tiến hành thiết lập tuần tự từng dịch vụ AWS từ mục **`5.3` → `5.12`**, cần chuẩn bị đầy đủ các điều kiện tiên quyết về tài khoản AWS, quyền truy cập mô hình Amazon Bedrock, tên miền / kho mã nguồn GitHub và bộ công cụ phát triển dưới đây.

---

### 1. Tài khoản AWS, Region & Quyền hạn (IAM & Bedrock)

* *Tài khoản AWS:* Tài khoản AWS đã kích hoạt, ưu tiên có AWS Credits hoặc ngân sách quản trị riêng cho dự án (**trần ngân sách `\$200.00/Quý`**).
* *AWS Region triển khai:* `ap-southeast-1` (Asia Pacific — Singapore) nhằm tối ưu độ trễ mạng cho người dùng tại Việt Nam.
* *Quyền IAM triển khai:* Thao tác dựng hạ tầng ban đầu của người vận hành sử dụng **AWS CloudShell** hoặc phiên SSO / IAM quản trị ngắn hạn (được cấp quyền trên VPC, IAM, S3, RDS, SQS, Cognito, SSM, EC2, CloudWatch, SNS, Budgets và Bedrock; riêng máy chủ EC2 runtime và pipeline GitHub Actions CI/CD cam kết **100% không dùng Access Key dài hạn**). Tuyệt đối **không dùng Root Account** cho thao tác vận hành hằng ngày.
* *Amazon Bedrock Model Access:* Đã kích hoạt quyền gọi 2 inference profiles của Claude trên **Amazon Bedrock**:
  * `global.anthropic.claude-haiku-4-5-20251001-v1:0` (dùng cho môi trường dev/test tiết kiệm chi phí)
  * `global.anthropic.claude-sonnet-4-6` (dùng cho buổi demo chất lượng cao)

---

### 2. Quy hoạch Tài nguyên & Trình tự Phụ thuộc (Triển khai từ `5.3` → `5.12`)

Khác với cách làm rời rạc, trong Workshop này bạn sẽ tự tay thiết lập và kiểm chứng toàn bộ tài nguyên từ con số 0 theo đúng **chuỗi phụ thuộc kỹ thuật** (không tạo tài nguyên sau nếu chưa có tài nguyên nền móng phía trước):

| Thứ tự | Mục | Nhóm tài nguyên AWS khởi tạo | Định danh chuẩn trên AWS (`ap-southeast-1`) | Phụ thuộc bắt buộc |
| :---: | :---: | :--- | :--- | :--- |
| **1** | **5.3** | **VPC, Subnets, Route Tables & SGs** | `aem-demo-vpc` (`10.20.0.0/16`), `aem-public-a` (`10.20.1.0/24`), `aem-private-a` (`10.20.11.0/24`), `aem-private-b` (`10.20.12.0/24`), `aem-demo-igw`, `aem-ec2-sg`, `aem-rds-sg` (**0 NAT Gateway**) | Nền móng gốc (Bắt buộc làm đầu tiên) |
| **2** | **5.4** | **IAM Roles, GitHub OIDC & S3 Buckets** | OIDC `token.actions.githubusercontent.com`, 3 roles (`aem-exammaker-ec2-role`, `aem-github-backend-deploy-role`, `aem-github-frontend-deploy-role`), 2 S3 buckets (`aem-dev-backend-artifacts-<unique-suffix>`, `aem-dev-frontend-artifacts-<unique-suffix>`) | Cần có trước khi tạo EC2 & chạy CI/CD |
| **3** | **5.5** | **Amazon RDS PostgreSQL 16** | `exammaker-dev-db-subnets`, `exammaker-dev-pg` (`db.t4g.micro`, `20 GiB gp3`, Single-AZ, Private Subnets) | Phụ thuộc VPC, Private Subnets & `aem-rds-sg` (**5.3**) |
| **4** | **5.6** | **Amazon SQS & Dead-Letter Queue** | `exammaker-dev-ai-jobs-dlq` & `exammaker-dev-ai-jobs` (`Visibility = 300s`, `Long Polling = 20s`, `maxReceiveCount = 3`) | Cần tạo DLQ trước Main Queue; cấp URL cho SSM |
| **5** | **5.7** | **Amazon Cognito & 3 RBAC Groups** | User Pool `exammaker-dev-users`, Public SPA Client `exammaker-dev-spa` (PKCE), 3 groups (`admin`, `head`, `teacher`) | Cấp `UserPoolId` & `ClientId` cho SSM và Frontend |
| **6** | **5.8** | **SSM Parameter Store** | **33 tham số chuẩn hóa** (`31` dưới `/exammaker/dev/*` + `2` dưới `/exammaker-ops/dev/*`) ở Tier `Standard` (\$0) | Phụ thuộc Endpoint/ID từ **5.4, 5.5, 5.6, 5.7** |
| **7** | **5.9** | **EC2, EBS, Elastic IP & SSM Runtime** | `aem-exammaker-ec2` (`t4g.small`, `30 GiB gp3` mã hóa), `aem-exammaker-eip` (`<ELASTIC_IP>`), SSM Managed Node `Online` | Phụ thuộc Public Subnet & SG (**5.3**), IAM Role (**5.4**), SSM Params (**5.8**) |
| **8** | **5.10** | **Domain HTTPS (Nginx) & CI/CD** | DNS `app.<your-domain>` → EIP, Nginx + Certbot HTTPS trên EC2, GitHub Actions deploy qua S3 & SSM Run Command | Phụ thuộc OIDC/S3 (**5.4**), Cognito Callback (**5.7**), EC2/SSM (**5.9**) |
| **9** | **5.11** | **CloudWatch & Amazon SNS** | SNS `exammaker-dev-alerts`, Log Group `/exammaker/dev/app` (7 ngày), 4 Metric Filters, **10/10 Standard Alarms** | Phụ thuộc metrics/logs từ RDS (**5.5**), SQS (**5.6**), EC2 (**5.9**), App (**5.10**) |
| **10** | **5.12** | **AWS Budgets (\$200/Quý)** | `exammaker-200usd-budget` (`Quarterly`, `Fixed \$200.00`, `Unblended costs`, 4 ngưỡng cảnh báo email) | Khóa trần ngân sách toàn bộ tài nguyên **5.3 → 5.11** |

---

### 3. Tên miền, Kho mã nguồn GitHub & Công cụ Máy trạm (Local Tools)

* *Tên miền (Custom Domain):* Đã sở hữu tên miền (ví dụ `<your-domain>`) để cấu hình bản ghi DNS `A` cho `app.<your-domain>` trỏ về Elastic IP của máy chủ EC2 ở mục `5.10`.
* *GitHub Repository:* Kho mã nguồn dự án có quyền cấu hình **GitHub Actions** để kết nối OIDC với AWS ở mục `5.4` và `5.10`.
* *Công cụ dòng lệnh trên máy trạm (hoặc AWS CloudShell):*

```bash
# Kiểm tra AWS CLI v2 và thông tin định danh tài khoản tại ap-southeast-1
aws --version
aws sts get-caller-identity --region ap-southeast-1

# Kiểm tra Git, .NET 10 SDK (Backend), Node.js (Frontend Next.js)
git --version
dotnet --version
node -v
```

{{% notice info %}}
**Cấu hình AWS CLI mặc định:** Đảm bảo chạy `aws configure` (hoặc `aws login` / SSO) với default region `ap-southeast-1` và output format `json` trước khi thực hiện các bước thiết lập và chạy bộ script kiểm chứng `./infra/*/verify-*.sh` ở mục `5.13`.
{{% /notice %}}
