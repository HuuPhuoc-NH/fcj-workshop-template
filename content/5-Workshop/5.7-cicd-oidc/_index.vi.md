---
draft: true
title: "CI/CD và GitHub OIDC"
date: 2026-11-29
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

# CI/CD và GitHub OIDC

## Workflow triển khai

GitHub Actions build, kiểm tra, đóng gói và deploy ứng dụng. Frontend và backend được deploy bằng workflow riêng để dễ review và retry. Workflow thành công phải để lại artifact có thể nhận biết và kết quả deploy có thể truy vết.

## Mô hình trust OIDC

OIDC token của GitHub cho phép workflow assume AWS IAM role mà không lưu access key lâu dài. Trust policy phải giới hạn subject vào đúng repository, branch `main` và tên workflow cần dùng. Role frontend và backend nên tách riêng.

> **Vị trí chờ ảnh — `5.7-01-github-actions-success.png`**  
> Chụp workflow `Deploy frontend` hoặc `Deploy backend` thành công. Che secret value trong log.

> **Vị trí chờ ảnh — `5.7-02-oidc-trust-policy.png`**  
> Chụp OIDC provider và điều kiện trong trust policy. Che account ID nếu cần.

## Repository variables

Các biến không nhạy cảm có thể gồm frontend bucket name, backend artifact bucket, Cognito domain, Cognito client ID, public URL và EC2 instance ID. Tên biến phải khớp chính xác với workflow. Secret value không được đưa vào báo cáo.

## Quyền tối thiểu

Frontend role chỉ nên truy cập đường frontend release và action cần thiết cho frontend workflow. Backend role chỉ nên truy cập backend artifact, action deploy qua SSM và resource cần cho backend workflow. Việc tách role giới hạn ảnh hưởng khi workflow có lỗi.

## Danh sách bằng chứng cần chụp

- [ ] Workflow thành công.
- [ ] OIDC provider đã cấu hình.
- [ ] Trust policy frontend/backend giới hạn đúng repo, branch và workflow.
- [ ] Tên repository variable hiển thị nhưng không có value nhạy cảm.
- [ ] Không ảnh nào có access key hoặc token.
