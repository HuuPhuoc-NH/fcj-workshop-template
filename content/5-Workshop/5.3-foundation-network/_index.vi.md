---
title: "Thiết lập Mạng nền tảng VPC, Subnets, Route Tables & Security Groups"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases:
  - "/vi/5-workshop/5.3-section/"
---

Trong bước thực hành đầu tiên này, chúng ta xây dựng nền móng mạng và bảo mật vành đai trên **Amazon VPC** tại region **`ap-southeast-1` (Singapore)**: gồm VPC `aem-demo-vpc` (`10.20.0.0/16`), tách biệt Public Subnet và 2 Private Subnets trên 3 Availability Zones, 2 Route Tables riêng biệt, Internet Gateway `aem-demo-igw`, **không sử dụng NAT Gateway (\$0)** và 2 Security Groups (`aem-ec2-sg`, `aem-rds-sg`) theo nguyên tắc **Least Privilege**.

{{% notice info %}}
**Tại sao bắt buộc phải thiết lập mục `5.3` đầu tiên?**
Trong kiến trúc AWS, **Amazon RDS PostgreSQL (`5.5`)** và **Amazon EC2 (`5.9`)** không thể khởi tạo nếu chưa có sẵn VPC, các dải Subnets Public/Private và cặp Security Groups (`aem-ec2-sg` → `aem-rds-sg`). Việc dựng lớp mạng chuẩn ngay từ đầu đảm bảo cô lập tuyệt đối cơ sở dữ liệu trong mạng nội bộ.
{{% /notice %}}

---

### 1. Thiết lập VPC, 3 Subnets, Internet Gateway & Định tuyến (Route Tables)

#### Quy hoạch địa chỉ mạng trên AWS (`ap-southeast-1`)

* *VPC:* `aem-demo-vpc` — CIDR `10.20.0.0/16`, bật cả `DNS hostnames = Enabled` và `DNS resolution = Enabled`.
* *Public Subnet (tầng Web/App):*
  * `aem-public-a` (`ap-southeast-1a`) — CIDR `10.20.1.0/24`
* *2 Private Subnets (tầng Cơ sở dữ liệu RDS trải trên 2 AZ):*
  * `aem-private-a` (`ap-southeast-1b`) — CIDR `10.20.11.0/24`
  * `aem-private-b` (`ap-southeast-1c`) — CIDR `10.20.12.0/24`
* *Internet Gateway:* `aem-demo-igw` gắn trực tiếp vào `aem-demo-vpc`.
* *Public Route Table (`aem-public-rt`):* liên kết với `aem-public-a`, gồm route nội bộ `10.20.0.0/16 → local` và route mặc định `0.0.0.0/0 → aem-demo-igw`.
* *Private Route Table (`aem-private-rt`):* liên kết với `aem-private-a` và `aem-private-b`, **chỉ giữ duy nhất route nội bộ `10.20.0.0/16 → local`**.
* *Tối ưu chi phí (No-NAT Architecture):* Danh sách NAT Gateway trống (`0 NAT gateways`), tiết kiệm hơn **\$32/tháng** chi phí cố định.

#### Bước 1: Kiểm tra cấu hình VPC, Subnets & 2 Route Tables

1. Mở **VPC → Your VPCs**, chọn `aem-demo-vpc` (`10.20.0.0/16`) và xác nhận trạng thái `Available` cùng `DNS hostnames` / `DNS resolution` đã bật.
2. Mở **Subnets** để kiểm tra `aem-public-a` (`10.20.1.0/24` tại `ap-southeast-1a`) được tách biệt hoàn toàn khỏi 2 subnet riêng tư `aem-private-a` (`10.20.11.0/24` tại `ap-southeast-1b`) và `aem-private-b` (`10.20.12.0/24` tại `ap-southeast-1c`).

![Chi tiết VPC aem-demo-vpc 10.20.0.0/16]({{< relurl "images/workshop-evidence/5.3-foundation-network/01-aem-demo-vpc-10-20-0-0-16-details.png" >}})

*Hình 5.3-1. Cấu hình chi tiết VPC `aem-demo-vpc` (`10.20.0.0/16`).*

3. Mở **Route tables → `aem-public-rt`** để xác nhận route `0.0.0.0/0` đi qua Internet Gateway `aem-demo-igw` ở trạng thái `Active`:

![Public route table aem-public-rt và route qua Internet Gateway]({{< relurl "images/workshop-evidence/5.3-foundation-network/02-public-route-table-aem-public-rt-and-internet-gateway-route.png" >}})

*Hình 5.3-2. Bảng định tuyến công khai (`aem-public-rt`) định tuyến lưu lượng Internet qua Internet Gateway.*

4. Mở **Route tables → `aem-private-rt`** để xác nhận 2 Private Subnets chỉ có route nội bộ `10.20.0.0/16 → local`, hoàn toàn không có đường ra Internet hay NAT Gateway:

![Private route table aem-private-rt chỉ có route nội bộ]({{< relurl "images/workshop-evidence/5.3-foundation-network/03-private-route-table-aem-private-rt-with-local-only-routing.png" >}})

*Hình 5.3-3. Bảng định tuyến riêng tư (`aem-private-rt`) cô lập hoàn toàn tầng cơ sở dữ liệu.*

---

### 2. Thiết lập Security Groups theo Nguyên tắc Quyền tối thiểu (Least Privilege)

Hệ thống sử dụng 2 Security Groups liên kết chặt chẽ theo mô hình **Security Group Chaining**:
* **`aem-ec2-sg`** *(Security Group cho máy chủ EC2 AI Exam Maker)*:
  * **Inbound:** Chỉ mở cổng HTTP `TCP 80` (`0.0.0.0/0`) và HTTPS `TCP 443` (`0.0.0.0/0`).
  * **Bảo mật không SSH:** Tuyệt đối **không mở cổng `TCP 22` (SSH)** — mọi thao tác quản trị máy chủ đều đi qua **AWS Systems Manager Session Manager**.
* **`aem-rds-sg`** *(Truy cập PostgreSQL bảo mật chỉ từ EC2)*:
  * **Inbound:** Chỉ mở cổng PostgreSQL `TCP 5432` với **Source** là chính ID của Security Group **`aem-ec2-sg`** (không mở theo IP tĩnh hay CIDR rộng).

#### Bước 2: Kiểm tra ranh giới bảo mật của `aem-ec2-sg` và `aem-rds-sg`

1. Mở **EC2 → Network & Security → Security Groups → `aem-ec2-sg`**, kiểm tra tab **Inbound rules** chỉ chứa cổng `80` và `443` (không có cổng `22`):

![Inbound rules của EC2 Security Group aem-ec2-sg]({{< relurl "images/workshop-evidence/5.3-foundation-network/04-ec2-security-group-aem-ec2-sg-inbound-rules.png" >}})

*Hình 5.3-4. Inbound rules của `aem-ec2-sg` chỉ mở HTTP/HTTPS và đóng hoàn toàn cổng 22 SSH.*

2. Mở tiếp **`aem-rds-sg`**, kiểm tra tab **Inbound rules** chỉ cho phép giao thức `PostgreSQL (TCP 5432)` đi từ nguồn `aem-ec2-sg`:

![Inbound rules của RDS Security Group aem-rds-sg]({{< relurl "images/workshop-evidence/5.3-foundation-network/05-rds-security-group-aem-rds-sg-inbound-rules.png" >}})

*Hình 5.3-5. `aem-rds-sg` chỉ chấp nhận kết nối PostgreSQL 5432 từ máy chủ thuộc `aem-ec2-sg`.*

---

### 3. Tài liệu Runbook & Kiểm chứng bằng AWS CLI

Toàn bộ mã hạ tầng và tài liệu vận hành mạng của dự án được quản lý tại `docs/aws-o2-vpc-security-groups.md` và thư mục `infra/`:

![Tài liệu repository và thư mục hạ tầng]({{< relurl "images/workshop-evidence/5.3-foundation-network/06-repository-documentation-and-infrastructure-folder.png" >}})

*Hình 5.3-6. Cấu trúc tài liệu runbook và thư mục hạ tầng trong repository.*

Chạy lệnh AWS CLI sau để kiểm chứng nhanh trạng thái VPC, 3 Subnets, 0 NAT Gateway và 2 Security Groups:

```bash
# Kiểm tra VPC aem-demo-vpc (10.20.0.0/16)
aws ec2 describe-vpcs \
  --filters "Name=tag:Name,Values=aem-demo-vpc" \
  --region ap-southeast-1 \
  --query 'Vpcs[*].{VpcId:VpcId,Cidr:CidrBlock,State:State}'

# Kiểm tra 3 Subnets (aem-public-a, aem-private-a, aem-private-b)
aws ec2 describe-subnets \
  --filters "Name=tag:Name,Values=aem-*" \
  --region ap-southeast-1 \
  --query 'Subnets[*].{Name:Tags[?Key==`Name`]|[0].Value,Cidr:CidrBlock,AZ:AvailabilityZone}' \
  --output table

# Kiểm tra 2 Security Groups (aem-ec2-sg và aem-rds-sg)
aws ec2 describe-security-groups \
  --filters "Name=group-name,Values=aem-ec2-sg,aem-rds-sg" \
  --region ap-southeast-1 \
  --query 'SecurityGroups[*].{Name:GroupName,GroupId:GroupId,Description:Description}' \
  --output table
```

{{% notice tip %}}
**Checklist hoàn tất Bước 5.3 (Cơ sở cho mục 5.5 RDS và 5.9 EC2):**
1. VPC `aem-demo-vpc` (`10.20.0.0/16`) ở trạng thái **Available**, đã bật DNS hostnames & DNS resolution.
2. Đã có đủ `aem-public-a` (`10.20.1.0/24` tại `1a`), `aem-private-a` (`10.20.11.0/24` tại `1b`) và `aem-private-b` (`10.20.12.0/24` tại `1c`).
3. `aem-public-rt` đi qua `aem-demo-igw`; `aem-private-rt` chỉ định tuyến nội bộ (**0 NAT Gateway**).
4. `aem-ec2-sg` chỉ mở cổng 80/443 (không mở cổng 22); `aem-rds-sg` chỉ mở cổng 5432 từ `aem-ec2-sg`.
{{% /notice %}}
