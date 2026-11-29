---
draft: true
title: "Dọn dẹp và bài học"
date: 2026-11-29
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

# Dọn dẹp và bài học

## Chính sách dọn dẹp

Dọn dẹp phải có kiểm soát vì tài khoản AWS có các resource dùng chung của dự án. Trước khi xóa, cần xác định owner, mục đích, dependency và resource đó có còn cần cho demo hoặc recovery hay không.

Các mục có thể review an toàn gồm artifact test cũ, SSM command tạm, log không còn cần, alarm cũ và failed test job. Không xóa EC2 dùng chung, RDS database, Cognito User Pool, S3 release bucket, IAM OIDC role hoặc snapshot khi chưa có xác nhận của nhóm.

> **Vị trí chờ ảnh — `5.10-01-resource-review.png`**  
> Chụp danh sách resource được review hoặc giữ lại ở chế độ chỉ đọc. Không mở delete confirmation hoặc thực hiện xóa chỉ để chụp ảnh.

## Bài học về chi phí và độ tin cậy

- Một EC2 và RDS Single-AZ giúp giảm chi phí demo nhưng không phải high availability production.
- RDS snapshot là bước an toàn quan trọng trước schema change.
- SQS giúp xử lý AI bền vững hơn trước request chậm và burst tạm thời.
- OIDC an toàn hơn việc lưu deployment key lâu dài.
- Fallback release giúp frontend vẫn có thể demo khi CloudFront chưa dùng được.
- Log, metric, alarm và job state giúp lỗi có thể chẩn đoán thay vì bị im lặng.

## Rà soát bằng chứng cuối cùng

Trước khi nộp Workshop, kiểm tra mỗi chương đã có ảnh cần thiết hoặc placeholder ghi rõ đang chờ ảnh. Kiểm tra caption, filename và hai ngôn ngữ khớp nhau. Xóa secret vô tình xuất hiện trong ảnh và chỉ commit các thay đổi thuộc worklog AWS.

## Danh sách bằng chứng cần chụp

- [ ] Đã review resource được giữ lại.
- [ ] Đã review artifact test tạm.
- [ ] Giữ lại snapshot và rollback evidence cần thiết.
- [ ] Tất cả ảnh đã che thông tin nhạy cảm.
- [ ] Hai bản ngôn ngữ build thành công.
