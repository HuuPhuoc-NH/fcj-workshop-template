---
title : "Tổng quan, Kiến trúc & Chi phí"
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
aliases:
  - "/vi/5-workshop/5.1-section/"
---

### 1. Giới thiệu AI Exam Maker

**AI Exam Maker** hỗ trợ giáo viên trung học phổ thông Việt Nam soạn câu hỏi và đề thi với sự trợ giúp của AI. Giáo viên chọn môn học, khối lớp, chương, dạng câu hỏi và mức độ nhận thức; nội dung AI sinh ra đi vào quy trình bản nháp (`Draft`) để giáo viên kiểm tra trước khi gửi duyệt và phê duyệt.

Dự án kết hợp **Next.js, ASP.NET Core .NET 10 và PostgreSQL** cùng các dịch vụ AWS, kết nối liền mạch các bước sinh câu hỏi, ngân hàng câu hỏi tái sử dụng, ghép đề, duyệt chéo và xuất đề trong khi vẫn giữ quyền quyết định học thuật thuộc về con người.

Bài Workshop này giải thích chi tiết kiến trúc và quy trình triển khai trong chương trình FCJ/FCAJ, dựa trên [mã nguồn commit `27c2ce7`](https://github.com/flwndyy/new-ai-exam-maker/tree/27c2ce71d8734176ac7d836255caf5087e4d9825) và sơ đồ kiến trúc chính thức của nhóm.

---

### 2. Mục tiêu Workshop

Sau khi hoàn thành các phần thực hành từ `5.3` đến `5.12`, người đọc có thể:
- Thiết lập hạ tầng mạng VPC tách biệt Public/Private Subnets và Security Groups theo nguyên tắc quyền tối thiểu mà không tốn chi phí NAT Gateway.
- Giải thích cách static frontend, .NET 10 API và .NET 10 Worker vận hành cùng nhau trên một máy chủ EC2 `t4g.small` quản trị hoàn toàn qua SSM Session Manager (không mở cổng 22 SSH).
- Phân biệt rõ lưu lượng truy cập web HTTPS (Nginx), luồng xử lý AI bất đồng bộ (SQS + DLQ + Amazon Bedrock) và luồng triển khai CI/CD không khóa tĩnh (GitHub OIDC → S3 → SSM Run Command → EC2).
- Trình bày vai trò của Amazon Cognito (PKCE + 3 nhóm RBAC), RDS PostgreSQL 16 Private và 33 tham số chuẩn hóa trên SSM Parameter Store (`31` dưới `/exammaker/dev/*` + `2` dưới `/exammaker-ops/dev/*`).
- Kiểm tra nhật ký CloudWatch Logs, 10 CloudWatch Alarms, cảnh báo SNS và hạn mức ngân sách AWS Budgets (\$200/Quý).

---

### 3. Kiến trúc AWS & Trình tự Triển khai Phụ thuộc

![Sơ đồ kiến trúc AWS của AI Exam Maker đánh số 1–16: Cognito, Nginx, API & Worker trên EC2, SQS, Bedrock, RDS PostgreSQL, Parameter Store, CloudWatch và CI/CD qua S3 & SSM]({{< relurl "images/workshop-evidence/5.1-workshop-overview/01-ai-exam-maker-aws-architecture-numbered-116-cognito-nginx-api-and-worker.png" >}})

*Hình 1. Sơ đồ kiến trúc AI Exam Maker chính thức của nhóm (đánh số 1–16). EC2 `t4g.small` (ARM64) chạy frontend, API và Worker; RDS PostgreSQL 16 dùng `db.t4g.micro`, Single-AZ.*

Toàn bộ hạ tầng đặt tại **`ap-southeast-1` (Singapore)**. Máy chủ EC2 nằm trong Public Subnet gắn Elastic IP (`<ELASTIC_IP>`), còn RDS nằm trong 2 Private Subnets. Tên miền ứng dụng (`app.<your-domain>`) trỏ về Elastic IP và Nginx xử lý HTTPS bằng chứng chỉ Let's Encrypt.

| Thành phần AWS | Trách nhiệm trong hệ thống | Mục thực hành tương ứng |
| :--- | :--- | :--- |
| **VPC, Subnets, Route Tables & Security Groups** | Tách biệt lớp truy cập công khai của EC2 (`aem-public-a`) khỏi lớp CSDL riêng tư (`aem-private-a/b`), `0` NAT Gateway, đóng cổng 22 SSH. | **Mục 5.3** |
| **IAM Roles, GitHub OIDC & S3 Artifact Buckets** | Xác thực OIDC không dùng Access Key dài hạn; cấp Instance Profile `aem-exammaker-ec2-role` và 2 kho S3 lưu gói release Frontend/Backend. | **Mục 5.4** |
| **Amazon RDS PostgreSQL 16** | Lưu người dùng, danh mục, câu hỏi, phiên bản đề thi, snapshot, job và audit log (`exammaker-dev-pg`, `db.t4g.micro`, Single-AZ, Private Subnets). | **Mục 5.5** |
| **Amazon SQS & Dead-Letter Queue** | Tách tác vụ sinh câu hỏi AI ra khỏi HTTP request (`exammaker-dev-ai-jobs` & `exammaker-dev-ai-jobs-dlq`, Visibility 300s, Long Polling 20s). | **Mục 5.6** |
| **Amazon Cognito** | Cung cấp đăng nhập Authorization Code + PKCE (`exammaker-dev-users`, App Client `exammaker-dev-spa`, 3 nhóm `admin`, `head`, `teacher`, tắt self-registration). | **Mục 5.7** |
| **SSM Parameter Store & AWS KMS** | Quản trị tập trung 33 tham số chuẩn hóa (`31` tham số ứng dụng dưới `/exammaker/dev/*` + `2` bí mật vận hành dưới `/exammaker-ops/dev/*`) mã hóa KMS ở phân tầng Standard (\$0). | **Mục 5.8** |
| **EC2 `t4g.small`, EBS `gp3`, Elastic IP & SSM** | Chạy Nginx, static frontend, .NET API và .NET Worker trên `aem-exammaker-ec2` (`30 GiB gp3`), quản trị qua SSM Fleet Manager / Session Manager. | **Mục 5.9** |
| **Nginx HTTPS Delivery & GitHub Actions CI/CD** | Phục vụ Next.js static export, reverse proxy `/api/*`, tự động deploy qua `GitHub Actions → S3 → SSM Run Command → EC2` kèm rollback 5 bản. | **Mục 5.10** |
| **CloudWatch Logs, Metrics, 10 Alarms & SNS** | Thu thập log `/exammaker/dev/app` (7 ngày), trích xuất 4 Metric Filters, đánh giá 10 Standard Alarms và gửi email qua `exammaker-dev-alerts`. | **Mục 5.11** |
| **AWS Budgets (\$200/Quý)** | Giám sát chi phí thực tế theo `Unblended costs` (`exammaker-200usd-budget`) với 4 ngưỡng cảnh báo (`50%`, `80%`, `100%`, `Forecasted 80%`). | **Mục 5.12** |

Bản triển khai hiện tại chủ động không dùng CloudFront, ALB, NAT Gateway hay RDS Multi-AZ để nằm gọn trong ngân sách **200 USD**. Dữ liệu ứng dụng lưu tại Singapore, nhưng profile `global.*` của Bedrock có thể định tuyến xử lý AI sang region khác — giao diện luôn cảnh báo giáo viên không nhập dữ liệu cá nhân hay tài liệu bản quyền vào ô ghi chú AI.

---

### 4. Luồng hoạt động chính của ứng dụng

1. **Đăng nhập:** Cognito xác thực giáo viên; API kiểm tra access token và tài khoản trong DB để xác định vai trò, tổ bộ môn và quyền sở hữu.
2. **Gửi yêu cầu sinh câu hỏi:** Giáo viên chọn tiêu chí; API kiểm tra quyền & hạn ngạch, tạo job `Queued` và gửi `jobId` vào SQS; frontend poll tiến độ.
3. **Sinh câu hỏi:** Worker khóa nhận job để tránh xử lý trùng, kiểm tra trần token trước mỗi lần gọi Bedrock, sau đó phân tích và kiểm tra schema đầu ra.
4. **Lọc trùng & thẩm định:** Tự động loại bỏ câu trùng trong lô hoặc trùng ngân hàng cùng môn/chương. Bước thẩm định đáp án độc lập áp dụng cho trắc nghiệm, đúng/sai và trả lời ngắn (tự luận do giáo viên đánh giá).
5. **Rà soát bản nháp:** Câu hỏi AI lưu ở trạng thái `Draft`; giáo viên kiểm tra nội dung, đáp án, lời giải, đánh dấu đã rà soát rồi gửi duyệt.
6. **Phê duyệt câu hỏi:** Tổ trưởng cùng bộ môn (hoặc quản trị viên) duyệt hoặc trả lại kèm góp ý; tác giả không được tự duyệt nội dung của mình.
7. **Ghép & duyệt đề thi:** Giáo viên nộp phiên bản gồm các câu hỏi đã `Approved`; thao tác nộp đóng băng nội dung thành snapshot bất biến kèm mã băm.
8. **Công bố & xuất đề:** Quản trị viên công bố phiên bản đã duyệt. Quy tắc phân quyền tách riêng đề học sinh khỏi bản đáp án & lời giải; hỗ trợ xuất PDF qua trình duyệt kèm công thức KaTeX.

---

### 5. Triển khai, Vận hành & Tóm tắt Chi phí

**Luồng CI/CD:** `GitHub Actions → S3 → SSM Run Command → EC2 → Nginx`

- Khi có thay đổi trên nhánh `main`, workflow frontend build Next.js ra `out/`, đóng gói kèm checksum SHA-256, tải lên S3 riêng tư và dùng SSM Run Command yêu cầu EC2 tải về, kiểm tra, giải nén và trỏ symlink `current` (giữ tối đa **5 bản release** để rollback nhanh).
- Workflow backend riêng biệt build API & Worker cho `linux-arm64` kèm EF Core migration bundle và triển khai qua S3 & SSM.
- **Dự toán & Kiểm soát chi phí (2 Tháng — đồng bộ đặc tả dự án):**

| Hạng mục | Cơ sở dự toán | USD/tháng | USD/2 tháng |
| :--- | :--- | ---: | ---: |
| **EC2** | `t4g.small`, khoảng 480 giờ/tháng (16 giờ/ngày) | 10.18 | 20.36 |
| **EBS** | `gp3`, 30 GB | 2.88 | 5.76 |
| **IPv4 công khai / Elastic IP** | 1 địa chỉ, tính cả thời gian EC2 dừng | 3.65 | 7.30 |
| **RDS PostgreSQL** | `db.t4g.micro`, Single-AZ, khoảng 480 giờ/tháng | 9.60 | 19.20 |
| **RDS storage và backup** | 20 GB cùng phần snapshot dự trù | 3.24 | 6.48 |
| **S3** | Lưu release và các request triển khai ở quy mô nhỏ | 0.40 | 0.80 |
| **Cognito** | Dự kiến trong hạn miễn phí của Essentials ở quy mô demo | 0.00 | 0.00 |
| **SQS và DLQ** | Dự kiến trong hạn 1 triệu request miễn phí/tháng | 0.00 | 0.00 |
| **CloudWatch** | Dự trù log, metric và alarm, retention log 7 ngày | 1.50 | 3.00 |
| **Bedrock** | Khoảng 500 job dev (\$0.024/job) và 100 job demo (\$0.072/job)/tháng | 19.20 | 38.40 |
| **Cộng vận hành** | | **50.65** | **101.30** |
| **Domain** | Dự trù một lần cho tên miền | — | 10.00 |
| **Dự phòng** | Dự phòng tăng tải, token, thời gian chạy hoặc chi phí ngoài giả định | — | 45.00 |
| **Tổng dự toán** | | | **156.30** |
| **Hạn mức AWS credit** | | | **200.00** |
| **Phần còn lại so với hạn mức** | | | **43.70** |

  - **Kịch bản chạy EC2 và RDS 24/7 (730 giờ/tháng):** Chi phí EC2 tăng thêm khoảng **\$10.60** và RDS tăng thêm **\$10.00**, nâng tổng dự toán 2 tháng lên **\$176.90** (đã gồm dự phòng \$45.00), vẫn còn dư **\$23.10** dưới trần **\$200.00**. Kết hợp hạn ngạch ứng dụng (10 lượt/người/ngày, tối đa 10 câu/lượt), trần token (100.000 token/người/ngày, 500.000 token/ngày toàn hệ thống), AWS Budgets (`Quarterly` \$200.00 — do AWS Budgets chỉ hỗ trợ các chu kỳ chuẩn `Daily`/`Monthly`/`Quarterly`/`Annually` mà không có chu kỳ 2 tháng, nên chọn `Quarterly` để bao trọn toàn bộ 2 tháng phát triển & demo trong một chu kỳ ngân sách duy nhất) và quy trình dọn dẹp triệt để (Mục 5.14).

---

### 6. Phạm vi, Trạng thái triển khai & Tài liệu tham khảo

Workshop tập trung vào quy trình soạn thảo, duyệt và xuất đề thi trên AWS. Tổ chức thi trực tuyến, nộp bài học sinh và chấm điểm tự động nằm ngoài phạm vi bài này.

- [Ngữ cảnh dự án: phạm vi, quy trình và kiến trúc](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/context.md)
- [AWS Runbook: mạng, EC2, RDS, DNS và HTTPS](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/aws-runbook.md)
- [Frontend CI/CD qua S3, SSM và EC2](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/aws-o7-frontend-cicd.md)
- [Worker sinh câu hỏi, lọc trùng và thẩm định đáp án](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/backend/src/ExamMaker.Application/Ai/Worker/AiJobProcessor.cs)
- [Quy trình duyệt câu hỏi](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/a6-question-workflow.md) và [phiên bản đề thi, snapshot & công bố](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/a7-exam-workflow.md)
