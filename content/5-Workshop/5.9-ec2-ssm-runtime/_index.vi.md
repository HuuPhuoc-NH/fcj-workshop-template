---
title: "Thiết lập Máy chủ EC2, EBS, Elastic IP & SSM Runtime"
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
aliases:
  - "/vi/5-workshop/5.9-section/"
---

Sau khi đã hoàn tất **VPC & Security Group `aem-ec2-sg` (`5.3`)**, **IAM Role `aem-exammaker-ec2-role` (`5.4`)** và **bộ tham số cấu hình SSM Parameter Store (`5.8`)**, trong phần này chúng ta triển khai và nghiệm thu máy chủ ứng dụng **Amazon EC2 (`aem-exammaker-ec2`)** sử dụng chip ARM64 Graviton `t4g.small`, ổ đĩa gốc EBS `30 GiB gp3` mã hóa, địa chỉ tĩnh Elastic IP `aem-exammaker-eip` (`<ELASTIC_IP>`) và quản trị hoàn toàn không cần SSH qua **AWS Systems Manager (SSM) Session Manager & Fleet Manager**.

---

### 1. Bảng Thông số Kỹ thuật Máy chủ Runtime (`ap-southeast-1`)

| Thành phần | Cấu hình thực tế trên AWS | Vai trò & Kiểm chứng |
| :--- | :--- | :--- |
| **EC2 Instance** | `aem-exammaker-ec2` (`<EC2_INSTANCE_ID>`), `t4g.small` (2 vCPUs, 2 GiB RAM, ARM64), Amazon Linux 2023 | Chạy đồng thời Nginx, Next.js static frontend, `.NET 10 API` và `.NET 10 Worker` |
| **Vị trí mạng & Bảo mật** | Public Subnet `aem-public-a` (`ap-southeast-1a`, Private IP `10.20.1.x`), Security Group `aem-ec2-sg` | Chỉ mở cổng 80/443, đóng cổng 22 SSH, kết nối nội bộ sang RDS qua `aem-rds-sg` |
| **Ổ đĩa gốc (Root EBS)** | `<EBS_VOLUME_ID>`, `/dev/xvda`, `30 GiB gp3` (`3,000 IOPS`, `125 MiB/s`), `Encrypted = true` | Mã hóa toàn bộ dữ liệu ổ đĩa runtime bằng KMS mà không giảm hiệu năng |
| **Địa chỉ IP tĩnh (Elastic IP)** | `aem-exammaker-eip` (`<ELASTIC_IP>`, `<EIP_ALLOCATION_ID>`) | Giữ cố định địa chỉ IPv4 công khai cho bản ghi DNS `app.<your-domain>` khi khởi động lại máy |
| **Định danh & Quản trị** | Instance Profile `aem-exammaker-ec2-role`, SSM Managed Node `PingStatus = Online` | Vận hành qua SSM Session Manager và nhận gói deploy tự động từ SSM Run Command |

---

### 2. Khởi tạo & Kiểm tra Máy chủ EC2 (`aem-exammaker-ec2`)

1. Mở **EC2 → Instances**, khởi tạo (hoặc chọn kiểm tra) máy chủ **`aem-exammaker-ec2`** đặt trong VPC `aem-demo-vpc`, Subnet `aem-public-a` (`ap-southeast-1a`), gắn Security Group `aem-ec2-sg` (tạo ở Mục 5.3) và IAM Instance Profile `aem-exammaker-ec2-role` (tạo ở Mục 5.4).
2. Xác nhận máy chủ ở trạng thái **`Running`**, `Status check: 3/3 checks passed` và loại máy là **`t4g.small`**:

![Máy chủ EC2 aem-exammaker-ec2 ở trạng thái Running]({{< relurl "images/workshop-evidence/5.9-ec2-ssm-runtime/01-running-ec2-instance-aem-exammaker-ec2.png" >}})

*Hình 5.9-1. Máy chủ `aem-exammaker-ec2` (`t4g.small`) ở trạng thái Running và vượt qua đầy đủ các bài kiểm tra sức khỏe.*

3. Tại tab **Details / Overview** của instance, kiểm tra địa chỉ Public IPv4 (`<ELASTIC_IP>`), Private IPv4 (`10.20.1.x`), Availability Zone (`ap-southeast-1a`) và IAM Role gắn kèm:

![Tổng quan thông tin mạng và định danh của EC2 aem-exammaker-ec2]({{< relurl "images/workshop-evidence/5.9-ec2-ssm-runtime/02-ec2-instance-overview.png" >}})

*Hình 5.9-2. Tổng quan máy chủ `aem-exammaker-ec2` với địa chỉ mạng và cấu hình runtime.*

---

### 3. Kiểm tra Ổ đĩa gốc EBS `30 GiB gp3` Mã hóa & Địa chỉ Tĩnh Elastic IP

#### Bước 1: Kiểm tra ổ đĩa EBS `gp3` đã bật Encryption

Chuyển sang tab **Storage** của máy chủ `aem-exammaker-ec2`, xác nhận thiết bị gốc là `/dev/xvda`, loại ổ cứng **`gp3`**, dung lượng **`30 GiB`** (`3,000 IOPS`, `125 MiB/s`) và trạng thái **`Encrypted: Yes`**:

![Kiểm tra ổ đĩa gốc EBS 30 GiB gp3 đã mã hóa]({{< relurl "images/workshop-evidence/5.9-ec2-ssm-runtime/03-ebs-volume-overview.png" >}})

*Hình 5.9-3. Ổ đĩa gốc EBS `30 GiB gp3` của máy chủ đã được bật mã hóa.*

#### Bước 2: Cấp phát & Gắn địa chỉ tĩnh Elastic IP (`aem-exammaker-eip`)

1. Mở **EC2 → Network & Security → Elastic IPs → Allocate Elastic IP address** và đặt thẻ tên **`aem-exammaker-eip`** (`<ELASTIC_IP>`).
2. Chọn **Actions → Associate Elastic IP address** để gắn cố định `aem-exammaker-eip` vào máy chủ `aem-exammaker-ec2`. Việc dùng Elastic IP đảm bảo tên miền HTTPS (`app.<your-domain>`) ở Mục 5.10 không bị đổi IP khi dừng/khởi động lại máy chủ.

---

### 4. Kiểm tra Quản trị Không dùng SSH qua AWS Systems Manager (SSM)

1. Mở **AWS Systems Manager → Node Tools → Fleet Manager** (hoặc **Managed nodes**).
2. Xác nhận máy chủ **`aem-exammaker-ec2`** hiển thị trạng thái **`Connection status: Online`** với SSM Agent phiên bản `3.3.5828.0`.
3. Khi cần truy cập terminal máy chủ để kiểm tra dịch vụ `nginx`, `exammaker-api.service` hoặc `exammaker-worker.service`, đội kỹ thuật bấm trực tiếp **Start session (Session Manager)** trên trình duyệt hoặc AWS CLI mà không cần mở cổng TCP 22 hay giữ file `.pem` SSH key.

![Máy chủ aem-exammaker-ec2 hiển thị Online trong Systems Manager Fleet Manager]({{< relurl "images/workshop-evidence/5.9-ec2-ssm-runtime/04-ssm-managed-node-overview.png" >}})

*Hình 5.9-4. Systems Manager Fleet Manager xác nhận `aem-exammaker-ec2` đang ở trạng thái Online.*

---

### 5. Kiểm chứng bằng AWS CLI

```bash
# Kiểm tra trạng thái máy chủ EC2, loại máy t4g.small, Elastic IP và IAM Instance Profile
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=aem-exammaker-ec2" "Name=instance-state-name,Values=running" \
  --region ap-southeast-1 \
  --query 'Reservations[0].Instances[0].{Id:InstanceId,Type:InstanceType,AZ:Placement.AvailabilityZone,PublicIp:PublicIpAddress,PrivateIp:PrivateIpAddress,Role:IamInstanceProfile.Arn}'

# Kiểm tra trạng thái kết nối SSM Managed Node (PingStatus = Online)
aws ssm describe-instance-information \
  --region ap-southeast-1 \
  --query 'InstanceInformationList[*].{InstanceId:InstanceId,PingStatus:PingStatus,Platform:PlatformName,AgentVersion:AgentVersion}'
```

{{% notice tip %}}
**Tối ưu Chi phí & Bảo mật Vận hành (Cost & Security Pillars):**
- Kiến trúc ARM64 Graviton (`t4g.small`) mang lại hiệu năng/chi phí cao hơn ~20% so với dòng x86 tương đương, đủ sức gánh đồng thời Nginx, static frontend, `.NET 10 API` và `.NET 10 Worker` trong ngân sách \$200.
- Quản trị qua **SSM Session Manager** kết hợp ổ đĩa **EBS `gp3` mã hóa** và **IAM Instance Profile** giúp loại bỏ hoàn toàn bề mặt tấn công brute-force SSH trên cổng 22.
{{% /notice %}}
