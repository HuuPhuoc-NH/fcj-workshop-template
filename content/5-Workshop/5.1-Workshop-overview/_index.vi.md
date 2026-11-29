---
title: "Tổng quan, kiến trúc và chi phí"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# Tổng quan, kiến trúc và chi phí

## 1. Giới thiệu AI Exam Maker

AI Exam Maker là nền tảng web hỗ trợ giáo viên và nhân sự bộ môn quản lý ngân hàng câu hỏi, tạo câu hỏi nháp bằng AI, rà soát nội dung, ghép đề và xuất tài liệu đề thi. Kết quả AI luôn là bản nháp cho đến khi con người kiểm tra.

> **Vị trí chờ ảnh — `5.1-01-ai-exam-maker-architecture.png`**  
> Chèn sơ đồ `Architectural` của nhóm vào đây.

## 2. Mục tiêu Workshop

Workshop ghi lại môi trường triển khai thật của nhóm: Cognito, S3, EC2 API và worker, RDS PostgreSQL, SQS, Bedrock, SSM, CloudWatch/SNS, IAM/OIDC, kiểm thử và dọn dẹp.

## 3. Kiến trúc và quyết định chi phí

Môi trường demo dùng một EC2 và RDS PostgreSQL Single-AZ để kiểm soát chi phí. Đây là trade-off cho demo, không phải cam kết high availability production. S3, SQS, CloudWatch, Cognito và IAM được dùng theo trách nhiệm riêng.

## 4. Luồng ứng dụng chính

Người dùng đăng nhập qua Cognito, frontend gọi API trên EC2, thao tác ngắn dùng RDS trực tiếp, còn request AI dài trở thành SQS job. Worker gọi Bedrock, lưu kết quả vào RDS và cập nhật trạng thái để frontend hiển thị.

## 5. Bằng chứng

- [ ] Sơ đồ kiến trúc.
- [ ] Ứng dụng đang chạy.
- [ ] Ảnh resource đã che secret.
