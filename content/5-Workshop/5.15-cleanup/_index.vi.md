---
title: "Dọn dẹp tài nguyên"
date: 2026-11-29
weight: 15
chapter: false
pre: " <b> 5.15. </b> "
aliases:
  - /5-workshop/5.16-cleanup/
  - /vi/5-workshop/5.16-cleanup/
---

Tài liệu hướng dẫn quy trình giải phóng toàn bộ tài nguyên hạ tầng của dự án **AI Exam Maker** tại region **`ap-southeast-1` (Singapore)** sau khi hoàn tất demo và đánh giá dự án, đảm bảo không phát sinh chi phí ngầm ngoài ý muốn.

{{% notice info %}}
**Lưu ý vận hành nếu chỉ tạm dừng qua đêm:** Khi chỉ chọn **Stop temporarily** đối với **Amazon RDS (`exammaker-dev-pg`)**, AWS chỉ giữ trạng thái dừng tối đa **7 ngày** và sẽ tự động khởi động lại sau đó, làm phát sinh chi phí theo giờ. Sau khi workshop/demo kết thúc, hãy thực hiện quy trình **Cleanup đầy đủ** theo đúng thứ tự phụ thuộc bên dưới.
{{% /notice %}}

---

## Bước 1: Làm rỗng và xóa các S3 Bucket

Amazon S3 không cho phép xóa trực tiếp bucket còn dữ liệu, vì vậy cần **Empty** trước rồi mới **Delete**:

1. Mở **Amazon S3** → chọn **General purpose buckets** ở menu trái.
2. Lần lượt chọn hai bucket dự án tại `ap-southeast-1`: **`exam-maker-frontend-cloudmiracle`** (static frontend) và **`aem-dev-backend-artifacts-9d07a0f131`** (backend release artifacts).
3. Bấm **Empty** → nhập `permanently delete` để xóa toàn bộ object và version.
4. Quay lại danh sách, chọn bucket lần nữa và bấm **Delete**.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/01-s3-empty-delete.png" alt="Làm rỗng và xóa các S3 Bucket">

## Bước 2: Xóa Amazon RDS PostgreSQL và kiểm tra Snapshot

1. Mở **Aurora and RDS** → chọn **Databases**.
2. Chọn **`exammaker-dev-pg`** (`PostgreSQL`, `db.t4g.micro`). Nếu đã bật **Deletion protection**, chọn **Modify**, bỏ chọn và **Apply immediately** trước khi xóa.
3. Bấm **Actions** → **Delete**.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/02-rds-select-delete.png" alt="Chọn xóa cơ sở dữ liệu RDS PostgreSQL">

4. Trong hộp thoại xác nhận:
   - **Bỏ chọn** `Create final snapshot` để tránh phí lưu snapshot.
   - **Bỏ chọn** `Retain automated backups` để không giữ backup có tính phí.
   - Gõ `delete me` vào ô xác nhận và bấm **Delete**.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/03-rds-confirm-delete.png" alt="Xác nhận xóa RDS không giữ snapshot và backup">

{{% notice warning %}}
**Kiểm tra bổ sung (Manual Snapshots):** Manual Snapshot tạo trước migration hoặc diễn tập khôi phục không tự động bị xóa khi xóa DB. Vào **Snapshots → Manual** và xóa các snapshot dự án còn lại bằng **Actions → Delete snapshot**.
{{% /notice %}}

## Bước 3: Terminate EC2 và kiểm tra EBS Volume rời

1. Mở **EC2** → chọn **Instances**.
2. Chọn **`aem-exammaker-ec2`** (`t4g.small`).
3. Bấm **Instance state** → **Terminate (delete) instance**.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/04-ec2-select-terminate.png" alt="Chọn Terminate cho EC2 instance">

4. Trong hộp thoại xác nhận, kiểm tra `Termination protection: Disabled` và root EBS (`30 GiB gp3`) sẽ được xóa cùng instance, sau đó bấm **Terminate (delete)**.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/05-ec2-confirm-terminate.png" alt="Xác nhận Terminate EC2 và xóa root EBS">

{{% notice warning %}}
**Kiểm tra bổ sung (Unattached EBS):** Sau khi instance chuyển sang `Terminated`, vào **Elastic Block Store → Volumes**, lọc `Volume state = Available`. Nếu còn volume rời của dự án, chọn **Actions → Delete volume** để tránh phí lưu trữ.
{{% /notice %}}

## Bước 4: Release Elastic IP tĩnh — *Quan trọng nhất*

AWS tính **$0.005/giờ (khoảng $3.65/tháng)** cho Public IPv4/Elastic IP được giữ trong account, kể cả sau khi EC2 đã terminate.

1. Trong EC2, mở **Network & Security → Elastic IPs**.
2. Chọn Elastic IP dự án **`aem-exammaker-eip`** sau khi EC2 chuyển sang `Terminated` (hoặc disassociate trước).
3. Bấm **Actions** → **Release Elastic IP addresses** → **Release**.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/06-eip-release.png" alt="Release Elastic IP của dự án">

## Bước 5: Rà soát tài nguyên mạng và dọn dịch vụ phụ trợ

1. **Xác nhận không có Load Balancer và NAT Gateway:**
   - Kiểm tra **EC2 → Load Balancing → Load Balancers** và xác nhận danh sách trống.
   - Kiểm tra **VPC → NAT gateways** và xác nhận danh sách trống.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/07-lb-nat-audit.png" alt="Xác nhận không còn Load Balancer và NAT Gateway">

2. **Dọn các dịch vụ cấu hình và giám sát còn lại:**
   - **Route 53:** nếu có Hosted Zone, xóa record `A`/`CNAME` và Hosted Zone của dự án.
   - **CloudWatch & SNS:** xóa `/exammaker/dev/app`, 10 alarm `exammaker-dev-*` và `exammaker-dev-alerts`.
   - **SQS:** xóa `exammaker-dev-ai-jobs` và `exammaker-dev-ai-jobs-dlq`.
   - **Cognito:** xóa User Pool `exammaker-dev-users`.
   - **SSM Parameter Store:** xóa parameter dưới `/exammaker/dev/*` và `/exammaker-ops/dev/*`.
   - **IAM & OIDC:** xóa các IAM Role dự án (`aem-exammaker-ec2-role`, `aem-github-*-deploy-role`), sau đó xóa GitHub OIDC provider `token.actions.githubusercontent.com` sau khi xác nhận không còn repository nào khác sử dụng provider này.
   - **VPC:** xóa `aem-demo-vpc` sau khi chắc chắn không dùng chung.
   - **Kiểm tra cuối:** sau 24 giờ, mở **AWS Billing and Cost Management → Bills** để xác nhận không còn dịch vụ phát sinh phí theo giờ.
