---
title : "Thiết lập Cơ sở dữ liệu Amazon RDS PostgreSQL 16"
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
aliases:
  - "/vi/5-workshop/5.5-section/"
---

Sau khi đã có VPC `aem-demo-vpc`, 2 Private Subnets (`aem-private-a`, `aem-private-b`) và Security Group `aem-rds-sg` ở **Mục 5.3**, trong phần này chúng ta triển khai cơ sở dữ liệu **Amazon RDS PostgreSQL 16.13** (`exammaker-dev-pg`) cô lập hoàn toàn trong mạng nội bộ, sử dụng dòng chip ARM64 Graviton `db.t4g.micro`, ổ đĩa `gp3` 20 GiB, mã hóa `aws/rds` (\$0) và sao lưu tự động 3 ngày.

---

### 1. Khởi tạo DB Subnet Group từ 2 Private Subnets (Đã tạo ở Mục 5.3)

#### Bước 1: Tạo DB Subnet Group trải trên 2 Availability Zones

1. Mở **Aurora and RDS** → menu trái chọn **Subnet groups → Create DB subnet group**.
2. Cấu hình thông tin cơ bản:
  * *Name:* `exammaker-dev-db-subnets`
  * *Description:* `Private DB subnet group for AI Exam Maker (dev)`
  * *VPC:* `aem-demo-vpc` (`10.20.0.0/16` — đã thiết lập ở Mục 5.3)
  * *Availability Zones:* chọn 2 AZ là `ap-southeast-1b` và `ap-southeast-1c`.

![Khởi tạo DB Subnet Group exammaker-dev-db-subnets]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/01-create-db-subnet-group-exammaker-dev-db-subnets.png" >}})

#### Bước 2: Gắn duy nhất 2 Private Subnets (Cô lập hoàn toàn khỏi Internet)

Chọn chính xác **2 Private Subnets** thuộc `aem-private-rt` (không có route ra Internet Gateway và không dùng NAT Gateway):
* *Private Subnet 1 (`aem-private-a`):* AZ `ap-southeast-1b` · CIDR `10.20.11.0/24`
* *Private Subnet 2 (`aem-private-b`):* AZ `ap-southeast-1c` · CIDR `10.20.12.0/24`

Bấm **Create** để hoàn tất.

![Gắn 2 Private Subnets 10.20.11.0/24 và 10.20.12.0/24]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/02-attach-2-private-subnets-10-20-11-0-24-and-10-20-12-0-24.png" >}})

---

### 2. Chọn Engine PostgreSQL 16, Single-AZ & Tài khoản Quản trị

#### Bước 1: Chọn phương thức khởi tạo & Template

1. Vào **Aurora and RDS → Databases → Create database**.
2. Chọn:
  * *Database creation method:* `Full configuration`
  * *Engine type:* `PostgreSQL`
  * *Templates:* `Dev/Test`

![Chọn Full configuration, PostgreSQL và Dev/Test template]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/03-select-full-configuration-postgresql-and-dev-test-template.png" >}})

#### Bước 2: Chọn chế độ Single-AZ tối ưu chi phí

Tại mục **Availability and durability**, chọn `Single-AZ DB instance deployment (1 instance)` (độ sẵn sàng **99.5% uptime**, `MultiAZ = false`) để tránh nhân đôi chi phí vận hành trong giai đoạn dev/demo.

![Chọn Single-AZ DB instance deployment]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/04-select-single-az-db-instance-deployment.png" >}})

#### Bước 3: Chọn phiên bản PostgreSQL 16 & Thông tin quản trị

* *Engine version:* `PostgreSQL 16.13-R2` (Tắt **RDS Extended Support** để không phát sinh phí gia hạn ngầm).
* *DB instance identifier:* `exammaker-dev-pg`
* *Master username:* `exammaker_admin`
* *Credentials management:* `Self managed` (mật khẩu sẽ được lưu bảo mật dưới dạng `SecureString` tại SSM Parameter Store ở Mục 5.8).

![Cấu hình PostgreSQL 16.13-R2, exammaker-dev-pg và exammaker_admin]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/05-configure-postgresql-16-13-r2-exammaker-dev-pg-and-exammaker-admin.png" >}})

---

### 3. Cấu hình db.t4g.micro, gp3 20 GiB & Mạng Private

#### Bước 1: Chọn cấu hình máy chủ `db.t4g.micro` & Ổ cứng `gp3`

1. **DB instance class:** chọn `Burstable classes (includes t classes)` → `db.t4g.micro` (**2 vCPUs, 1 GiB RAM**, EBS Bandwidth lên đến **2,085 Mbps**, Network lên đến **5 Gbps**, chi phí chỉ ~\$0.020/giờ).
2. **Storage type & Capacity:** `General Purpose SSD (gp3)`, **Allocated storage = `20` GiB** (Baseline **3,000 IOPS**, **125 MiBps**).
3. **Storage autoscaling:** `Enabled`, khóa trần **Maximum storage threshold = `40` GiB** để phòng tránh phình dung lượng ngoài kiểm soát.

![Cấu hình instance db.t4g.micro và ổ cứng gp3 20 GiB]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/06-configure-db-t4g-micro-instance-and-gp3-20-gib-storage.png" >}})

#### Bước 2: Thiết lập kết nối Private & Security Group `aem-rds-sg`

* *VPC:* `aem-demo-vpc`
* *DB subnet group:* `exammaker-dev-db-subnets`
* *Public access:* `No` (`PubliclyAccessible = false` — tuyệt đối không gán Public IP cho cơ sở dữ liệu).
* *VPC security group:* chọn `Existing` → **`aem-rds-sg`** (đã tạo ở Mục 5.3, chỉ mở duy nhất cổng TCP `5432` cho Security Group `aem-ec2-sg`).

![Cấu hình mạng Private, Public access No và Security Group aem-rds-sg]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/07-configure-private-networking-public-access-no-and-security-group-aem-rds.png" >}})

---

### 4. Cấu hình Database exammaker, Mã hóa KMS & Sao lưu Tự động

#### Thiết lập cơ sở dữ liệu ban đầu, Mã hóa KMS & Automated Backup 3 Ngày

Mở mục **Additional configuration** và cấu hình các thông số bảo mật & sao lưu:
* *Initial database name:* `exammaker`
* *DB parameter group:* `default.postgres16` (mặc định ép kết nối mã hóa `rds.force_ssl = 1`).
* *Encryption:* `Enable encryption` với AWS managed KMS key `(default) aws/rds` (**\$0**).
* *Automated Backup:* `Enabled`
  * *Backup retention period:* `3` days (nằm gọn trong hạn mức 20 GB backup miễn phí).
  * *Backup window:* `13:00` UTC (`20:00` giờ Việt Nam), **Duration = `0.5` hours** (30 phút).

Bấm **Create database** để khởi tạo instance `exammaker-dev-pg` và ghi lại **Endpoint** sau khi chuyển sang trạng thái `Available` để nạp vào SSM Parameter Store ở Mục 5.8.

![Cấu hình database exammaker, mã hóa aws/rds và Automated Backup 3 ngày]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/08-configure-exammaker-database-aws-rds-encryption-and-3-day-automated-back.png" >}})

---

### 5. Kiểm chứng bằng AWS CLI

```bash
# Chạy script nghiệm thu tự động cho RDS PostgreSQL 16
./infra/rds/verify-rds.sh

# Hoặc kiểm tra trạng thái, Private access và Encryption qua AWS CLI
aws rds describe-db-instances \
  --db-instance-identifier exammaker-dev-pg \
  --region ap-southeast-1 \
  --query 'DBInstances[0].{Status:DBInstanceStatus,EngineVer:EngineVersion,Class:DBInstanceClass,Storage:AllocatedStorage,MaxStorage:MaxAllocatedStorage,Public:PubliclyAccessible,Encrypted:StorageEncrypted,MultiAZ:MultiAZ,BackupDays:BackupRetentionPeriod}'
```

{{% notice tip %}}
**Tối ưu Chi phí & Bảo mật (Cost & Security Pillars):**
- Đặt RDS hoàn toàn trong **2 Private Subnets** (`PubliclyAccessible = false`) và không dùng NAT Gateway giúp tiết kiệm hơn **\$32/tháng** mà vẫn cô lập hoàn toàn CSDL khỏi Internet.
- Tắt **RDS Extended Support** và chọn **Single-AZ `db.t4g.micro`** giúp giữ chi phí instance ở mức **~\$0.020/giờ** (**\$9.60/tháng** theo lịch vận hành 480 giờ/tháng, cộng **\$3.24/tháng** cho 20 GB storage & backup snapshot như trong đặc tả dự án), đồng thời khóa trần Storage Autoscaling ở `40 GiB`.
{{% /notice %}}
