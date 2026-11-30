---
title: "Bằng chứng mạng và bảo mật nền tảng"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases:
  - /5-workshop/5.11-foundation-network/
  - /vi/5-workshop/5.11-foundation-network/
---

Phần này ghi lại nền tảng mạng AWS của O2: VPC `aem-demo-vpc`, subnet public/private, route table tách biệt, không dùng NAT Gateway và Security Group theo nguyên tắc least privilege.

Mục tiêu là giới hạn entry point public ở tầng EC2, còn database nằm trong private subnet. Các ảnh dưới đây là bằng chứng read-only của các network object cuối cùng.

## VPC, subnet và định tuyến

- **VPC:** `aem-demo-vpc`, CIDR `10.20.0.0/16`.
- **Subnet:** `aem-public-a`, `aem-private-a` và `aem-private-b`.
- **Public route table:** route mặc định `0.0.0.0/0` đi qua Internet Gateway; private route table chỉ giữ route nội bộ VPC.
- **Tối ưu chi phí:** danh sách NAT Gateway trống, đúng với kiến trúc không NAT.

### Bước 1: Kiểm tra VPC và bố cục subnet

Trong **VPC → Your VPCs**, chọn `aem-demo-vpc` và xác nhận DNS hostnames/DNS resolution đã bật. Sau đó mở **Subnets** để kiểm tra `aem-public-a` được tách khỏi `aem-private-a` và `aem-private-b`.

![Chi tiết aem-demo-vpc](/fcj-workshop-template/images/5.11_1-vpc.png)

*Hình 5.11-1. Chi tiết VPC.*

![Public route table](/fcj-workshop-template/images/5.11_3-public-route-table-details.png)

*Hình 5.11-2. Public route table và route qua Internet Gateway.*

![Private route table](/fcj-workshop-template/images/5.11_4-private-route-table-details.png)

*Hình 5.11-3. Private route table chỉ có route nội bộ.*

Phân tách này thể hiện rõ luồng dự kiến: HTTP/HTTPS từ Internet đi vào EC2 web tier, còn RDS trong private subnet chỉ được truy cập qua quan hệ giữa các Security Group.

## Bằng chứng Security Group

- `aem-ec2-sg` chỉ mở HTTP/HTTPS; không mở SSH port 22.
- `aem-rds-sg` chỉ cho phép PostgreSQL 5432 từ `aem-ec2-sg`.

### Bước 2: Kiểm tra ranh giới bảo mật

EC2 Security Group có rule web nhưng không có port 22. RDS Security Group dùng ID của EC2 group làm source thay vì mở PostgreSQL cho Internet.

![Rule của EC2 Security Group](/fcj-workshop-template/images/5.11_5-ec2-security-group-rules.png)

*Hình 5.11-4. Rule của EC2 Security Group.*

![Rule của RDS Security Group](/fcj-workshop-template/images/5.11_6-rds-security-group-rules.png)

*Hình 5.11-5. RDS PostgreSQL chỉ nhận kết nối từ EC2 Security Group.*

Đây là bằng chứng cho O2: application host có thể kết nối database, nhưng client Internet tùy ý thì không.

## Bằng chứng trong repository

Implementation và runbook nằm trong `docs/aws-o2-vpc-security-groups.md` và `infra/`; tài liệu không chứa ID hoặc ARN thật cần che giấu.

![Tài liệu repository](/fcj-workshop-template/images/5.11_7-github-docs.png)

*Hình 5.11-6. Tài liệu repository và thư mục hạ tầng.*

### Checklist xác minh

1. VPC ở trạng thái **Available**, CIDR `10.20.0.0/16`.
2. Public route table có route Internet Gateway đang **Active**.
3. Private route table không có route NAT.
4. EC2 chỉ mở HTTP/HTTPS; RDS chỉ mở PostgreSQL từ EC2 group.
