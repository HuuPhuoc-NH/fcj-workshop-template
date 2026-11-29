---
title: "Tổng quan, kiến trúc và chi phí"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# TỔNG QUAN, KIẾN TRÚC VÀ CHI PHÍ

## 1. Giới thiệu AI Exam Maker

**AI Exam Maker** hỗ trợ giáo viên trung học phổ thông Việt Nam chuẩn bị câu hỏi và đề thi bằng AI. Giáo viên chọn môn, khối, chương, dạng câu hỏi, độ khó và mức độ nhận thức. Nội dung được sinh ra đi vào quy trình nháp để giáo viên kiểm tra trước khi review và approve.

Dự án kết hợp frontend Next.js, API và worker ASP.NET Core .NET 10, PostgreSQL cùng các dịch vụ AWS. Hệ thống liên kết việc sinh câu hỏi, ngân hàng câu hỏi có thể tái sử dụng, ghép đề, review, approve và xuất tài liệu, trong đó quyết định học thuật vẫn thuộc về người review.

Workshop này trình bày kiến trúc và luồng triển khai của dự án trong chương trình FCJ/FCAJ. Nội dung ghi lại môi trường AWS của nhóm, các trade-off của bản demo và những minh chứng cần thu thập để triển khai an toàn.

## 2. Mục tiêu Workshop

Sau khi hoàn thành các phần thực hành, người đọc có thể:

- Giải thích frontend tĩnh, API và worker phối hợp trên môi trường demo EC2 hiện tại như thế nào.
- Phân biệt traffic của trình duyệt, xử lý AI bất đồng bộ, database traffic và deployment traffic.
- Mô tả vai trò của Cognito, security group, IAM, SSM Parameter Store, SQS và RDS.
- Theo dõi luồng tạo câu hỏi, review, approve và tạo phiên bản đề.
- Kiểm tra release, log, alarm, snapshot và giới hạn sử dụng AI trong phạm vi chi phí của nhóm.
- Thu thập minh chứng deploy và rollback an toàn mà không để lộ credential.

## 3. Kiến trúc AWS

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/5-Workshop/5.1-workshop-overview/Architectural.jpg" alt="Kiến trúc AWS của AI Exam Maker" style="width: 100%; max-width: 1200px; height: auto;">
<figcaption>Hình 1: Kiến trúc AI Exam Maker do nhóm cung cấp.</figcaption>
</figure>

Ứng dụng được triển khai tại `ap-southeast-1` (Singapore). Bản demo có kiểm soát chi phí hiện dùng một EC2 cho Nginx, frontend tĩnh, .NET API và .NET worker. RDS PostgreSQL được tách thành lớp database và là nguồn trạng thái nghiệp vụ bền vững.

| Thành phần | Trách nhiệm |
| --- | --- |
| VPC, subnet và Internet Gateway | Tách đường ứng dụng công khai khỏi lớp database riêng tư. |
| EC2 và Nginx | Phục vụ frontend, kết thúc HTTPS, proxy `/api/*`, chạy API và worker. |
| ASP.NET Core API | Xác thực request, kiểm tra quyền, quản lý câu hỏi/đề và tạo AI job. |
| .NET Worker, SQS và DLQ | Xử lý AI job ngoài HTTP request, retry và xử lý lỗi. |
| Amazon Bedrock | Sinh câu hỏi nháp và hỗ trợ kiểm tra đáp án tùy loại câu hỏi. |
| Amazon RDS PostgreSQL | Lưu user, permission, danh mục, câu hỏi, đề, job, snapshot và audit log. |
| Amazon Cognito | Cung cấp luồng đăng nhập và cấp token. |
| S3 và GitHub Actions | Lưu artifact release và build/deploy qua OIDC role. |
| Systems Manager | Quản trị bằng Session Manager và deploy bằng Run Command. |
| Parameter Store và KMS | Lưu cấu hình runtime và bảo vệ giá trị mã hóa bằng quyền IAM. |
| CloudWatch và SNS | Thu log, metric, đánh giá alarm và thông báo cho nhóm. |

Bản deploy hiện tại không tuyên bố CloudFront, ALB, NAT Gateway hoặc RDS Multi-AZ là thành phần production đang hoạt động. Đây có thể là hướng nâng cấp sau này; bản demo giữ hạ tầng trong giới hạn chi phí và phạm vi vận hành của nhóm.

## 4. Luồng hoạt động chính

1. **Đăng nhập:** Cognito xác thực giáo viên. API kiểm tra access token, tài khoản nội bộ, role, department và quy tắc ownership.
2. **Yêu cầu câu hỏi:** Giáo viên chọn tiêu chí. API kiểm tra quyền và quota, tạo job `Queued`, gửi `jobId` vào SQS; frontend theo dõi tiến trình.
3. **Sinh câu hỏi:** Worker nhận job để tránh xử lý trùng, kiểm tra giới hạn trước mỗi lần gọi Bedrock, sau đó parse và validate kết quả.
4. **Lọc và kiểm tra:** Loại câu hỏi trùng trong batch hoặc trong bank cùng môn/chương. Kiểm tra đáp án tùy dạng câu hỏi; câu tự luận cần người đánh giá.
5. **Review bản nháp:** Câu hỏi AI được lưu ở trạng thái `Draft`. Giáo viên kiểm tra nội dung, đáp án và giải thích rồi đánh dấu reviewed.
6. **Approve câu hỏi:** Trưởng bộ môn cùng department hoặc administrator approve hoặc trả về kèm feedback. Tác giả không được tự review bài của mình.
7. **Ghép và review đề:** Giáo viên submit version bằng các câu `Approved`. Hệ thống tạo snapshot nội dung bất biến và hash.
8. **Publish và export:** Administrator publish version đã duyệt. Quyền truy cập tách đề học sinh khỏi đáp án/giải thích; trình duyệt hỗ trợ xuất PDF.

## 5. Triển khai, vận hành và chi phí

**Luồng CI/CD:** `GitHub Actions → S3 → SSM Run Command → EC2 → Nginx`

- Frontend workflow build Next.js, đóng gói release kèm checksum, upload vào S3 private và yêu cầu EC2 tải, verify, giải nén rồi đổi release `current` qua SSM.
- Backend workflow publish API, worker và migration artifact. Worker chạy bất đồng bộ và cập nhật trạng thái job cho API/database.
- CloudWatch thu log và alarm cho API, worker, queue và instance. SNS có thể báo khi alarm chuyển sang ALARM.
- Tạo RDS manual snapshot trước migration thay đổi schema hoặc backend deployment rủi ro.
- Kiểm soát chi phí bằng AWS Budget, quota ứng dụng, giới hạn token AI, thời gian chạy demo và cleanup sau demo.

## 6. Phạm vi, trạng thái thực hiện và tài liệu tham khảo

Workshop bao phủ việc chuẩn bị và xuất đề trên AWS. Phạm vi hiện tại gồm xác thực, sinh câu hỏi, human review, department approval, snapshot phiên bản đề, deploy, monitoring và minh chứng rollback. Online exam, student submission và automatic grading nằm ngoài phạm vi hiện tại nếu chưa được triển khai ở revision sau.

### Trạng thái thực hiện

- Đã ghi lại luồng deploy frontend, API và worker.
- Đã ghi lại Cognito authentication và authorization ở application.
- Đã ghi lại vai trò của RDS PostgreSQL, SQS/DLQ, Bedrock, SSM, CloudWatch/SNS, IAM/OIDC và S3.
- Các vị trí chờ ảnh đã chỉ rõ minh chứng cần lấy từ AWS Console.

### Tài liệu tham khảo

- Proposal và sơ đồ kiến trúc trong worklog này.
- Tài liệu AWS về Cognito, RDS, SQS, Systems Manager, CloudWatch, SNS, IAM, S3 và Bedrock.
- GitHub Actions workflow và OIDC trust policy của repository dự án.

> **Minh chứng cần chụp cho trang này:** sơ đồ kiến trúc, mối quan hệ EC2/RDS, một luồng ứng dụng thành công và ảnh deploy/monitoring đã che thông tin nhạy cảm.
