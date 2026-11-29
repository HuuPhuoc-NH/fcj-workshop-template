---
draft: true
title: "Tổng quan dự án"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# Tổng quan dự án AI Exam Maker

## Mục đích

AI Exam Maker là ứng dụng web dành cho giáo viên trung học phổ thông và nhân sự phụ trách bộ môn. Hệ thống hỗ trợ toàn bộ quy trình chuẩn bị đề: quản lý ngân hàng câu hỏi, tạo câu hỏi nháp bằng AI, rà soát và duyệt nội dung, ghép các phiên bản đề, sau đó xuất đề học sinh và tài liệu đáp án.

Quyết định quan trọng của thiết kế là kết quả AI luôn được xem là bản nháp. Giáo viên phải kiểm tra nội dung trước khi câu hỏi được sử dụng trong đề đã duyệt. Nhờ vậy nền tảng hỗ trợ công việc nhưng không loại bỏ trách nhiệm của con người trong việc đánh giá nội dung.

> **Vị trí chờ ảnh — `5.1-01-application-home.png`**  
> Chụp trang chủ ứng dụng đang chạy rồi chèn ảnh vào vị trí này.

## Người dùng và trách nhiệm

- Giáo viên tạo, rà soát, tái sử dụng câu hỏi và chuẩn bị đề.
- Nhân sự phụ trách bộ môn rà soát hoặc duyệt câu hỏi theo quy trình của bộ môn.
- Quản trị viên quản lý người dùng, quyền, danh mục và cấu hình ứng dụng.

Frontend cung cấp trải nghiệm người dùng, còn backend chịu trách nhiệm kiểm tra request và thực thi các quy tắc cuối cùng. Token Cognito xác định người đã đăng nhập, nhưng backend vẫn kiểm tra quyền hiện tại của người dùng trong database.

## Luồng sử dụng chính

1. Người dùng mở frontend và đăng nhập qua Amazon Cognito.
2. Frontend gửi request đã xác thực đến backend API.
3. Người dùng chọn môn, khối, chương, dạng câu hỏi, độ khó và số lượng.
4. Backend kiểm tra request và tạo AI job khi cần sinh câu hỏi.
5. Worker xử lý job và lưu câu hỏi nháp vào PostgreSQL.
6. Người dùng xem lại và chỉnh sửa câu hỏi nháp.
7. Câu hỏi đã duyệt có thể được tái sử dụng để ghép đề.
8. Ứng dụng có thể xuất đề học sinh và tài liệu đáp án.

> **Vị trí chờ ảnh — `5.1-02-complete-user-flow.png`**  
> Chụp một luồng hoàn chỉnh an toàn: đăng nhập, mở khu vực câu hỏi, gửi một request thử nghiệm không chứa dữ liệu nhạy cảm và hiển thị trạng thái kết quả. Không chụp mật khẩu hoặc token.

## Phạm vi dự án và trách nhiệm của AWS

- Amazon Cognito xử lý xác thực.
- Amazon S3 lưu frontend release và backend artifact.
- CloudFront là lớp phân phối frontend được ưu tiên khi khả dụng.
- Amazon EC2 chạy API và background worker trong môi trường demo hiện tại.
- Amazon RDS for PostgreSQL lưu dữ liệu nghiệp vụ bền vững.
- Amazon SQS tách AI job dài khỏi request API đồng bộ.
- Amazon Bedrock cung cấp khả năng tạo câu hỏi nháp có hỗ trợ AI.
- CloudWatch và SNS phục vụ log, metric và cảnh báo vận hành.
- Systems Manager và Parameter Store hỗ trợ quản trị có kiểm soát và cấu hình runtime.
- GitHub Actions và IAM OIDC tự động hóa deploy mà không dùng access key lâu dài.

## Lý do chọn AWS

AWS cung cấp identity, object storage, relational database, queue, AI inference, monitoring và tích hợp deploy được quản lý. Nhờ đó nhóm có thể mô phỏng kiến trúc cloud thực tế nhưng vẫn kiểm soát chi phí: môi trường demo cố ý dùng một EC2 và RDS Single-AZ theo trade-off đã nêu trong proposal.

## Danh sách bằng chứng cần chụp

- [ ] Trang chủ ứng dụng đang chạy.
- [ ] Một luồng sử dụng hoàn chỉnh.
- [ ] Sơ đồ kiến trúc.
- [ ] Ảnh không chứa mật khẩu, access key, token, secret hoặc dữ liệu cá nhân không cần thiết.
