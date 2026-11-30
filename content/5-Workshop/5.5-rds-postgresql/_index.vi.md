---
title: "Thiết lập Amazon RDS PostgreSQL 16"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
aliases:
  - /5-workshop/5.4-rds-postgresql/
  - /vi/5-workshop/5.4-rds-postgresql/
---

Trong phần này, chúng ta triển khai database **Amazon RDS PostgreSQL 16.13-R2** (`exammaker-dev-pg`) bên trong 2 **Private Subnet** (`aem-private-a` và `aem-private-b`) của `aem-demo-vpc`. Database sử dụng instance ARM64 Graviton `db.t4g.micro`, storage **20 GiB gp3**, mã hóa bằng key `aws/rds` ($0) và backup tự động trong 3 ngày.

---

## 1. Tạo DB Subnet Group

### Bước 1: Tạo DB Subnet Group trên 2 Availability Zone

1. Mở **Aurora and RDS** → chọn **Subnet groups** → bấm **Create DB subnet group**.
2. Cấu hình subnet group:

   - **Name:** `exammaker-dev-db-subnets`
   - **Description:** `Private DB subnet group for AI Exam Maker (dev)`
   - **VPC:** `aem-demo-vpc` (`10.20.0.0/16` — 3 Subnet, 3 Availability Zone)
   - **Availability Zones:** chọn 2 AZ (`ap-southeast-1b` và `ap-southeast-1c`).

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-4.png" alt="Tạo DB Subnet Group exammaker-dev-db-subnets">

### Bước 2: Chỉ gắn 2 Private Subnet (cô lập khỏi Internet)

Chỉ chọn **2 Private Subnet** không có route tới Internet Gateway và không sử dụng NAT Gateway:

- **Private Subnet 1** (`aem-private-a`): AZ `ap-southeast-1b`, CIDR `10.20.11.0/24`
- **Private Subnet 2** (`aem-private-b`): AZ `ap-southeast-1c`, CIDR `10.20.12.0/24`

Bấm **Create** để hoàn tất.

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-4.2.png" alt="Gắn hai private subnet">

---

## 2. Chọn PostgreSQL 16, Single-AZ và thông tin đăng nhập

### Bước 1: Chọn phương thức tạo và template

1. Mở **Aurora and RDS** → **Databases** → **Create database**.
2. Chọn:

   - **Database creation method:** `Full configuration`
   - **Engine type:** `PostgreSQL`
   - **Templates:** `Dev/Test`

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-5.png" alt="Chọn Full configuration, PostgreSQL và Dev/Test">

### Bước 2: Chọn triển khai Single-AZ để tiết kiệm chi phí

Trong **Availability and durability**, chọn **Single-AZ DB instance deployment (1 instance)** (`99.5% uptime`, `MultiAZ = false`) để không nhân đôi chi phí compute theo giờ trong môi trường phát triển và demo.

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-5.2.png" alt="Chọn triển khai Single-AZ">

### Bước 3: Chọn PostgreSQL 16 và thông tin master

- **Engine version:** `PostgreSQL 16.13-R2` (tắt **RDS Extended Support** để tránh phí hỗ trợ mở rộng).
- **DB instance identifier:** `exammaker-dev-pg`
- **Master username:** `exammaker_admin`
- **Credentials management:** `Self managed` (lưu mật khẩu master an toàn dưới dạng `SecureString` trong SSM Parameter Store).

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-5.4.png" alt="Cấu hình PostgreSQL 16.13-R2 và thông tin đăng nhập">

---

## 3. Cấu hình db.t4g.micro, gp3 20 GiB và private network

### Bước 1: Chọn instance db.t4g.micro và storage gp3

1. **DB instance class:** chọn **Burstable classes (includes t classes)** → `db.t4g.micro` (2 vCPU, 1 GiB RAM, băng thông EBS tối đa 2.085 Mbps, network tối đa 5 Gbps, khoảng $0.020/giờ).
2. **Storage type & capacity:** `General Purpose SSD (gp3)`, **Allocated storage = 20 GiB** (3.000 IOPS và 125 MiBps cơ bản).
3. **Storage autoscaling:** **Enabled**, giới hạn **Maximum storage threshold = 40 GiB** để tránh chi phí storage tăng ngoài dự kiến.

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-6.png" alt="Cấu hình db.t4g.micro và gp3 storage">

### Bước 2: Cấu hình kết nối private và security group

Cấu hình network cho database như sau:

- **VPC:** `aem-demo-vpc`
- **DB subnet group:** `exammaker-dev-db-subnets`
- **Public access:** `No` (không expose database bằng Public IP).
- **VPC security group:** chọn `aem-rds-sg` (chỉ cho phép TCP port `5432` từ Security Group của backend EC2).

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-6.2.png" alt="Cấu hình private network và security group">

---

## 4. Cấu hình database exammaker, mã hóa và backup

### Cấu hình database ban đầu, KMS encryption và backup tự động

Mở rộng **Additional configuration** và đặt các thông số bảo mật, backup:

- **Initial database name:** `exammaker`
- **DB parameter group:** `default.postgres16` (bật kết nối mã hóa qua `rds.force_ssl = 1`).
- **Encryption:** **Enable encryption**, dùng AWS managed KMS key mặc định `aws/rds` ($0).
- **Automated Backup:** **Enabled**
  - **Backup retention period:** `3 days` (nằm trong dung lượng backup miễn phí 20 GiB).
  - **Backup window:** `13:00 UTC` (`20:00` giờ Việt Nam), **Duration = 0.5 hours** (30 phút).

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-7.png" alt="Cấu hình database exammaker, mã hóa và backup">

Bấm **Create database** để khởi tạo `exammaker-dev-pg`.

---

## 5. Kiểm tra bằng AWS CLI

Chạy script kiểm tra tự động cho RDS PostgreSQL 16:

```bash
# Chạy script kiểm tra RDS PostgreSQL 16
./infra/rds/verify-rds.sh

# Hoặc kiểm tra trạng thái, private access và encryption bằng AWS CLI
aws rds describe-db-instances \
  --db-instance-identifier exammaker-dev-pg \
  --region ap-southeast-1 \
  --query 'DBInstances[0].{Status:DBInstanceStatus,Class:DBInstanceClass,Public:PubliclyAccessible,Encrypted:StorageEncrypted,MultiAZ:MultiAZ}'
```

> **Mẹo — Lý do về chi phí và bảo mật**
>
> - Cô lập RDS hoàn toàn trong **2 Private Subnet** (`PubliclyAccessible = false`) và không dùng NAT Gateway giúp tiết kiệm hơn $32/tháng, đồng thời chặn truy cập Internet công khai.
> - Tắt **RDS Extended Support** và dùng **Single-AZ `db.t4g.micro`** giữ chi phí compute khoảng $0.020/giờ; Storage Autoscaling được giới hạn ở 40 GiB.

