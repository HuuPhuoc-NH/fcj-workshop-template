---
title: "Domain, S3 và kiến trúc phân phối"
weight: 14
chapter: false
pre: " <b> 5.14. </b> "
---

Phần này tổng hợp O4 và O5. Project lưu frontend artifact và backend artifact trong S3, đồng thời sử dụng luồng EC2/Nginx theo repository hiện tại.

Trang này tách thiết kế phân phối ban đầu khỏi trạng thái đang triển khai. Repository ghi nhận một thay đổi kiến trúc: CloudFront đã được bỏ và Nginx trên EC2 trở thành luồng phân phối hiện tại.

## Kiểm tra trạng thái hiện tại

### Bước 1: Kiểm tra nơi lưu artifact

- **S3:** `exam-maker-frontend-cloudmiracle` lưu frontend artifact; `aem-dev-backend-artifacts-9d07a0f131` lưu backend release artifact.

Frontend bucket chứa static release output, còn backend bucket giữ release artifact để deploy lặp lại và rollback. Cả hai bucket cần được giữ private và truy cập bằng IAM role của project.

![Các S3 bucket của project](/fcj-workshop-template/images/5.14_1-s3-buckets.png)

*Hình 5.14-1. Danh sách S3 bucket gồm nơi lưu frontend và backend artifact.*

### Bước 2: Kiểm tra HTTPS delivery host
- **HTTPS:** Nginx và Certbot là luồng phân phối hiện tại trên EC2; runbook là `docs/aws-o4-domain-https.md`.

EC2 là origin hiện tại. Nginx terminate HTTPS, forward `/api` tới backend service và phục vụ frontend build. Hook gia hạn certificate được quản lý cùng cấu hình deploy.

![Bằng chứng delivery host](/fcj-workshop-template/images/5.13_2-ec2-instance-overview.png)

*Hình 5.14-2. EC2 delivery host của kiến trúc hiện tại.*

### Bước 3: Ghi nhận quyết định bỏ CloudFront
- **Lưu ý kiến trúc:** repository ghi nhận CloudFront đã được bỏ vào ngày 27/11/2026. Vì vậy kiểm tra AWS cho thấy hiện không có CloudFront distribution, hosted zone hoặc ACM certificate đang hoạt động trong account/region đã kiểm tra; Workshop không khẳng định các tài nguyên này đang tồn tại.

Danh sách S3 bucket và cấu hình phân phối được ghi nhận từ phiên xác minh AWS. Điều này tránh trình bày thiết kế CloudFront cũ như kiến trúc đang triển khai.

## Checklist xác minh

1. Frontend và backend artifact nằm trong đúng S3 bucket.
2. Nginx/Certbot là luồng HTTPS hiện tại trên EC2.
3. Không mô tả CloudFront, ACM hoặc Route 53 là đang hoạt động khi console không có tài nguyên.
