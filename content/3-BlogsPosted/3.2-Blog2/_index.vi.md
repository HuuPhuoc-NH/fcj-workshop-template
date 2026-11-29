---
title: "Blog 2"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# KIẾN TRÚC HỆ THỐNG AI EXAM MAKER TRÊN AWS

AI Exam Maker là hệ thống hỗ trợ nhà trường tạo, quản lý và sử dụng ngân hàng câu hỏi. Kiến trúc được thiết kế theo hướng tách frontend, backend, cơ sở dữ liệu và các dịch vụ xử lý bất đồng bộ. Cách tổ chức này giúp mỗi thành phần có trách nhiệm rõ ràng, dễ triển khai và có thể mở rộng theo nhu cầu.

## Mục tiêu của kiến trúc

- Cung cấp giao diện web cho giáo viên, trưởng bộ môn và quản trị viên.
- Xác thực người dùng bằng Amazon Cognito và kiểm tra quyền ở backend.
- Lưu trữ dữ liệu nghiệp vụ trong PostgreSQL trên Amazon RDS.
- Đưa các tác vụ tạo câu hỏi bằng AI vào hàng đợi để xử lý nền.
- Triển khai frontend tĩnh trên S3 và phục vụ qua CloudFront.
- Chạy API và worker trên EC2, kết nối với các dịch vụ AWS bằng IAM role thay vì access key cố định.

## Luồng request chính

Người dùng truy cập frontend và đăng nhập thông qua Amazon Cognito. Frontend gửi request đến backend API. API kiểm tra access token, đọc quyền và trạng thái người dùng, sau đó thực hiện nghiệp vụ hoặc tạo một job AI.

Các job dài được đưa vào Amazon SQS. Worker trên EC2 đọc message, gọi Amazon Bedrock để sinh nội dung, lưu kết quả và trạng thái vào RDS. Nhờ queue, request của người dùng không phải chờ toàn bộ quá trình AI hoàn tất.

## Các thành phần trong kiến trúc

### Người dùng và Amazon Cognito

Người dùng đăng nhập bằng Cognito User Pool. Frontend nhận token và gửi access token trong request đến API. Backend kiểm tra issuer, client, thời hạn và `token_use`, sau đó tra cứu quyền thật trong cơ sở dữ liệu. Token không tự quyết định toàn bộ quyền ứng dụng.

### Frontend trên Amazon S3 và CloudFront

Frontend được build thành các file tĩnh và upload lên Amazon S3. CloudFront phân phối nội dung đến người dùng với độ trễ tốt hơn. Trong trường hợp cần fallback, CloudFront có thể chuyển request phù hợp về origin được cấu hình.

### Backend API trên Amazon EC2

Backend .NET chạy trên EC2, cung cấp API cho quản lý người dùng, danh mục, câu hỏi, đề thi và các nghiệp vụ liên quan. EC2 sử dụng instance profile để gọi các dịch vụ AWS cần thiết, giúp tránh lưu access key trong source code hoặc file cấu hình.

### PostgreSQL trên Amazon RDS

RDS PostgreSQL lưu dữ liệu người dùng, phân quyền, danh mục, câu hỏi, phiên bản đề, AI job và audit log. Việc tách cơ sở dữ liệu khỏi máy chạy API giúp quản lý dữ liệu tập trung và hỗ trợ backup, snapshot cũng như khả năng phục hồi.

### Amazon SQS và worker

API tạo job ở trạng thái `Queued` rồi gửi message vào SQS. Worker nhận message, xử lý theo cơ chế retry và cập nhật trạng thái `Running`, `Succeeded` hoặc `Failed`. Queue giúp hấp thụ các yêu cầu tăng đột biến và tách phần xử lý lâu khỏi request HTTP.

### Amazon Bedrock

Worker gọi model được phê duyệt trên Amazon Bedrock để hỗ trợ sinh câu hỏi. Kết quả không được đưa thẳng cho người dùng mà phải qua các bước kiểm tra, lưu job và quy trình review phù hợp. Cách làm này giúp duy trì kiểm soát chất lượng và chi phí.

### CloudWatch, SNS và Parameter Store

CloudWatch dùng để thu thập log và metric của API, worker và hệ thống. SNS có thể gửi cảnh báo khi metric vượt ngưỡng. Parameter Store giữ các cấu hình runtime như connection string, queue URL và thông tin dịch vụ; các giá trị nhạy cảm không được commit vào repository.

### GitHub Actions và IAM/OIDC

GitHub Actions build frontend hoặc backend và triển khai lên AWS. Workflow dùng OIDC để assume IAM role theo repository, branch và workflow đã được giới hạn trong trust policy. Nhờ vậy pipeline không cần lưu AWS access key lâu dài trong GitHub.

## Luồng tạo câu hỏi bằng AI

1. Người dùng chọn môn, chủ đề, khối và số lượng câu hỏi.
2. API kiểm tra quyền, quota và tính hợp lệ của request.
3. API tạo AI job ở trạng thái `Queued` và gửi `jobId` vào SQS.
4. Worker lấy message, gọi Bedrock và lưu câu hỏi nháp vào RDS.
5. Người dùng xem kết quả và thực hiện bước rà soát hoặc chỉnh sửa.
6. Câu hỏi chỉ được đưa vào quy trình tiếp theo khi vượt qua các kiểm tra nghiệp vụ cần thiết.

## Bảo mật và khả năng vận hành

Kiến trúc áp dụng nguyên tắc least privilege cho IAM, không dùng access key trên EC2, giới hạn quyền OIDC theo workflow và branch, đồng thời tách dữ liệu nhạy cảm khỏi source code. Các tác vụ bất đồng bộ có retry và trạng thái rõ ràng. Log, metric, cảnh báo và snapshot RDS giúp nhóm theo dõi hệ thống và chuẩn bị cho sự cố.

## Kết luận

Kiến trúc AI Exam Maker kết hợp các dịch vụ AWS theo đúng vai trò: Cognito cho identity, S3 và CloudFront cho frontend, EC2 cho API và worker, RDS cho dữ liệu, SQS cho xử lý bất đồng bộ, Bedrock cho AI, và CloudWatch/SNS cho quan sát. Việc phân tách này giúp hệ thống dễ hiểu, dễ triển khai và phù hợp để mở rộng khi số lượng người dùng và job AI tăng lên.

## Hình ảnh kiến trúc

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog2-architecture.jpg" alt="Kiến trúc hệ thống AI Exam Maker trên AWS" style="width: 100%; max-width: 1200px; height: auto;">
<figcaption>Hình 1: Kiến trúc tổng thể của hệ thống AI Exam Maker trên AWS.</figcaption>
</figure>
