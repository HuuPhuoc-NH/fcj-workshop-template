---
title : "Dọn dẹp tài nguyên"
weight : 14
chapter : false
pre : " <b> 5.14. </b> "
aliases:
  - "/vi/5-workshop/5.14-section/"
  - "/vi/5-workshop/5.16-section/"
  - "/vi/5-workshop/5.15-cleanup/"
  - "/vi/5-workshop/5.16-cleanup/"
---

Tài liệu hướng dẫn quy trình giải phóng toàn bộ tài nguyên hạ tầng của dự án **AI Exam Maker** (đã khởi tạo từ **Mục 5.3 đến Mục 5.12**) tại region **`ap-southeast-1` (Singapore)** sau khi hoàn tất demo và đánh giá dự án, đảm bảo không phát sinh bất kỳ chi phí ngầm nào ngoài ý muốn.

{{% notice warning %}}
Chỉ dọn sau khi kết thúc demo và lưu dữ liệu, bản sao lưu, log cùng bằng chứng cần nộp. Bỏ final snapshot hoặc xóa snapshot chỉ áp dụng khi đã quyết định không cần giữ dữ liệu. Trước khi xóa OIDC provider, kiểm tra tất cả role/repository dùng chung; nếu còn bên sử dụng thì giữ provider và chỉ xóa role riêng của dự án.
{{% /notice %}}

{{% notice info %}}
**Lưu ý về mặt vận hành (nếu chỉ tạm dừng qua đêm trước ngày demo):**
Khi chỉ dừng tạm thời (`Stop temporarily`) đối với **Amazon RDS (`exammaker-dev-pg`)**, AWS chỉ giữ trạng thái dừng tối đa **7 ngày** và sẽ **tự động khởi động lại sau 7 ngày** làm phát sinh chi phí theo giờ trở lại. Do đó, sau khi hoàn tất workshop / demo, bắt buộc thực hiện quy trình **xóa triệt để (Cleanup)** theo đúng thứ tự phụ thuộc ngược dưới đây.
{{% /notice %}}

---

#### Bước 1: Làm rỗng và xóa 2 S3 Artifact Buckets (Tạo ở Mục 5.4; sử dụng ở Mục 5.10)

Amazon S3 không cho phép xóa trực tiếp bucket còn chứa dữ liệu bên trong, vì vậy cần làm rỗng (`Empty`) trước khi xóa (`Delete`):

1. Mở **Amazon S3** → menu trái chọn **General purpose buckets** `(1)`.
2. Lần lượt chọn 2 bucket của dự án tại region `ap-southeast-1` `(2)` gồm **`aem-dev-frontend-artifacts-<unique-suffix>`** (chứa static frontend release packages) và **`aem-dev-backend-artifacts-<unique-suffix>`** (chứa backend release artifacts).
3. Bấm nút **Empty** `(3)` → nhập cụm từ xác nhận `permanently delete` để xóa toàn bộ object và version bên trong.
4. Quay lại danh sách, chọn lại từng bucket và bấm **Delete** `(4)` để xóa hoàn toàn.

![Làm rỗng và xóa các S3 Buckets]({{< relurl "images/workshop-evidence/5.14-cleanup/01-empty-and-delete-s3-buckets.png" >}})

---

#### Bước 2: Xóa cơ sở dữ liệu Amazon RDS PostgreSQL, Snapshot & DB Subnet Group (Đã tạo ở Mục 5.5)

1. Mở **Aurora and RDS** → menu trái chọn **Databases** `(1)`.
2. Chọn instance **`exammaker-dev-pg`** (`PostgreSQL 16.13`, `db.t4g.micro`) `(2)` *(Lưu ý: nếu trước buổi demo đã bật `Deletion protection`, bấm **Modify** → bỏ chọn *Enable deletion protection* → chọn *Apply immediately* trước khi xóa)*.
3. Bấm **Actions** `(3)` → chọn **Delete** `(4)`.

![Chọn xóa cơ sở dữ liệu Amazon RDS PostgreSQL]({{< relurl "images/workshop-evidence/5.14-cleanup/02-select-delete-on-amazon-rds-postgresql.png" >}})

4. Tại hộp thoại xác nhận **Delete exammaker-dev-pg instance**:
   - **Bỏ chọn (uncheck)** ô `Create final snapshot` (tránh phát sinh phí lưu trữ snapshot \$0.095/GB-tháng).
   - **Bỏ chọn (uncheck)** ô `Retain automated backups` (không giữ lại bản sao lưu tự động có tính phí sau khi xóa).
   - Gõ cụm từ xác nhận `delete me` vào ô trống và bấm nút **Delete**.
5. Sau khi instance `exammaker-dev-pg` đã bị xóa hoàn toàn, vào menu trái **Subnet groups**, chọn **`exammaker-dev-db-subnets`** và bấm **Delete** (để giải phóng liên kết với 2 Private Subnets trước khi xóa VPC ở Bước 5).

![Xác nhận xóa RDS exammaker-dev-pg không giữ snapshot và backup]({{< relurl "images/workshop-evidence/5.14-cleanup/03-confirm-rds-deletion-without-final-snapshot-or-automated-backups.png" >}})

{{% notice warning %}}
**Lưu ý kiểm tra bổ sung (Manual Snapshots):** Các bản sao lưu thủ công (*Manual Snapshots* tạo trước khi chạy migration lớn hoặc khi diễn tập khôi phục) **không tự động mất đi** khi xóa DB instance. Sau bước trên, vào menu trái **Snapshots → tab Manual**, kiểm tra nếu còn tồn đọng bản snapshot cũ nào của dự án thì chọn **Actions → Delete snapshot** để xóa sạch.
{{% /notice %}}

---

#### Bước 3: Hủy máy chủ EC2 (Terminate Instance) & Kiểm tra ổ cứng EBS rời (Đã tạo ở Mục 5.9)

1. Mở **EC2** → menu trái chọn **Instances** `(1)`.
2. Tick chọn máy chủ **`aem-exammaker-ec2`** (`t4g.small`, `<EC2_INSTANCE_ID>`) `(2)`.
3. Bấm **Instance state** (kế bên nút **Actions**) `(3)` → chọn **Terminate (delete) instance** `(4)`.

![Chọn Terminate máy chủ EC2 aem-exammaker-ec2]({{< relurl "images/workshop-evidence/5.14-cleanup/04-select-terminate-on-ec2-instance-aem-exammaker-ec2.png" >}})

4. Tại hộp thoại xác nhận **Terminate (delete) instance**, kiểm tra trạng thái `Termination protection: Disabled` cùng thông báo mặc định ổ đĩa gốc EBS (`30 GiB gp3`, `<EBS_VOLUME_ID>`) sẽ tự động xóa kèm theo máy chủ, sau đó bấm **Terminate (delete)**.

![Xác nhận Terminate máy chủ EC2 kèm ổ đĩa gốc EBS]({{< relurl "images/workshop-evidence/5.14-cleanup/05-confirm-ec2-termination-along-with-root-ebs-volume.png" >}})

{{% notice warning %}}
**Lưu ý kiểm tra bổ sung (Ổ cứng EBS rời — Unattached Volumes):** Sau khi máy chủ EC2 đã chuyển hẳn sang trạng thái `Terminated`, vào menu trái **Elastic Block Store → Volumes**, lọc trạng thái `Volume state = Available` (các ổ đĩa nằm rời không gắn vào máy nào). Nếu còn sót ổ đĩa `Available` nào, chọn **Actions → Delete volume** để tránh bị tính phí lưu trữ \$0.096/GB-tháng.
{{% /notice %}}

---

#### Bước 4: Giải phóng địa chỉ IP tĩnh (Release Elastic IP) — *Quan trọng nhất* (Đã tạo ở Mục 5.9)

AWS thu phí **\$0.005/giờ (~\$3.65/tháng)** đối với mọi địa chỉ Public IPv4 / Elastic IP giữ trong tài khoản, kể cả khi máy chủ EC2 đã bị xóa.

1. Trong giao diện **EC2**, kéo menu trái xuống mục **Network & Security → Elastic IPs** `(1)`.
2. Tick chọn địa chỉ **`aem-exammaker-eip`** (`<ELASTIC_IP>`) của dự án `(2)` *(đảm bảo thực hiện sau khi EC2 đã chuyển hẳn sang `Terminated`, hoặc chọn **Actions → Disassociate Elastic IP address** trước)*.
3. Bấm **Actions** `(3)` → chọn **Release Elastic IP addresses** `(4)` → bấm **Release** để trả lại địa chỉ IP cho AWS.

![Giải phóng địa chỉ tĩnh Elastic IP aem-exammaker-eip]({{< relurl "images/workshop-evidence/5.14-cleanup/06-release-elastic-ip-aem-exammaker-eip.png" >}})

---

#### Bước 5: Rà soát Tài nguyên Mạng & Dọn dẹp Toàn bộ Dịch vụ Phụ trợ (`5.3` → `5.12`)

1. **Xác nhận không tồn tại Load Balancer & NAT Gateway:**
   - Kiểm tra mục **EC2 → Load Balancing → Load Balancers** đảm bảo danh sách trống (`0 load balancers`).
   - Kiểm tra mục **VPC → NAT gateways** đảm bảo danh sách trống (`0 NAT gateways` — tuân thủ kiến trúc tiết kiệm ngân sách \$200).

![Xác nhận danh sách Load Balancers trống]({{< relurl "images/workshop-evidence/5.14-cleanup/07-verify-zero-load-balancers-in-ap-southeast-1.png" >}})

2. **Dọn dẹp triệt để các dịch vụ cấu hình, định danh, mạng & giám sát còn lại (khớp 100% từ Mục 5.3 đến 5.12):**
   - **Amazon CloudWatch & SNS (Mục 5.11):** xóa 10 Alarms `exammaker-dev-*`, xóa Log Group `/exammaker/dev/app` (kèm 4 Metric Filters) và xóa SNS Topic `exammaker-dev-alerts`.
   - **Amazon SQS (Mục 5.6):** xóa 2 hàng đợi `exammaker-dev-ai-jobs` và `exammaker-dev-ai-jobs-dlq`.
   - **Amazon Cognito (Mục 5.7):** xóa Cognito Domain prefix `exammaker-dev-<unique-prefix>`, sau đó xóa User Pool `exammaker-dev-users` (`ap-southeast-1_<POOL_ID>`).
   - **AWS Systems Manager Parameter Store (Mục 5.8):** xóa toàn bộ 31 tham số dưới `/exammaker/dev/*` và 2 tham số dưới `/exammaker-ops/dev/*` (tổng 33 tham số).
   - **AWS IAM & GitHub OIDC (Mục 5.4):** xóa 3 IAM Roles (`aem-exammaker-ec2-role`, `aem-github-backend-deploy-role`, `aem-github-frontend-deploy-role`) và xóa Identity Provider `token.actions.githubusercontent.com`.
   - **Amazon VPC (Mục 5.3):** sau khi EC2 và RDS đã xóa xong, vào **VPC → Your VPCs**, chọn **`aem-demo-vpc`** (`10.20.0.0/16`) → **Actions → Delete VPC** (hệ thống sẽ tự động gỡ kèm 3 Subnets `aem-public-a`, `aem-private-a`, `aem-private-b`, 2 Route Tables `aem-public-rt`, `aem-private-rt`, Internet Gateway `aem-demo-igw` và 2 Security Groups `aem-ec2-sg`, `aem-rds-sg`).
   - **AWS Budgets (Mục 5.12) & Kiểm tra Hóa đơn cuối cùng:** giữ lại (hoặc xóa) budget `exammaker-200usd-budget`, và sau 24 giờ mở **AWS Billing and Cost Management → Bills** để xác nhận không còn dịch vụ nào tiếp tục nhảy phí theo giờ.
