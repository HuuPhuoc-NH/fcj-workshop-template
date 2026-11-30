---
title: "Domain, S3 và kiến trúc phân phối"
weight: 14
chapter: false
pre: " <b> 5.14. </b> "
---

# Domain, S3 và kiến trúc phân phối

Phần này tổng hợp O4 và O5. Project lưu frontend artifact và backend artifact trong S3, đồng thời sử dụng luồng EC2/Nginx theo repository hiện tại.

## Kiểm tra trạng thái hiện tại

- **S3:** `exam-maker-frontend-cloudmiracle` lưu frontend artifact; `aem-dev-backend-artifacts-9d07a0f131` lưu backend release artifact.
- **HTTPS:** Nginx và Certbot là luồng phân phối hiện tại trên EC2; runbook là `docs/aws-o4-domain-https.md`.
- **Lưu ý kiến trúc:** repository ghi nhận CloudFront đã được bỏ vào ngày 27/11/2026. Vì vậy kiểm tra AWS cho thấy hiện không có CloudFront distribution, hosted zone hoặc ACM certificate đang hoạt động trong account/region đã kiểm tra; Workshop không khẳng định các tài nguyên này đang tồn tại.

Danh sách S3 bucket và cấu hình phân phối được ghi nhận từ phiên xác minh AWS. Điều này tránh trình bày thiết kế CloudFront cũ như kiến trúc đang triển khai.
