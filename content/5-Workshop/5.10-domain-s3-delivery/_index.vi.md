---
title: "Domain, S3 và kiến trúc phân phối"
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
aliases:
  - /5-workshop/5.13-domain-s3-delivery/
  - /vi/5-workshop/5.13-domain-s3-delivery/
---

Phần này tổng hợp O4 và O5: luồng domain/HTTPS và thiết kế lưu trữ/phân phối artifact qua S3. Repository hiện tại ghi nhận thay đổi kiến trúc, vì vậy trang này tách thiết kế CloudFront ban đầu khỏi luồng EC2/Nginx đang hoạt động.

Trang này tách thiết kế phân phối ban đầu khỏi trạng thái đang triển khai. Repository ghi nhận một thay đổi kiến trúc: CloudFront đã được bỏ và Nginx trên EC2 trở thành luồng phân phối hiện tại.

## Kiểm tra trạng thái hiện tại

| Hạng mục | Kết quả cần đạt | Bằng chứng hoặc nguồn |
| --- | --- | --- |
| Artifact storage | Frontend và backend release artifact được lưu trong S3 | Danh sách S3 bucket |
| HTTPS entry point | Nginx/Certbot phục vụ endpoint EC2 hiện tại | `docs/aws-o4-domain-https.md` |
| Bảo mật | Bucket private, truy cập bằng role | Cấu hình IAM/S3 |
| Ghi nhận kiến trúc | CloudFront được ghi là đã bỏ khỏi deployment hiện tại | Runbook trong repository |

### Bước 1: Kiểm tra nơi lưu artifact

- **S3:** `exam-maker-frontend-cloudmiracle` lưu frontend artifact; `aem-dev-backend-artifacts-9d07a0f131` lưu backend release artifact.

Frontend bucket chứa static release output, còn backend bucket giữ release artifact để deploy lặp lại và rollback. Cả hai bucket cần được giữ private và truy cập bằng IAM role của project.

![Các S3 bucket của project](/fcj-workshop-template/images/5.13_1-s3-buckets.png)

*Hình 5.13-1. Danh sách S3 bucket gồm nơi lưu frontend và backend artifact.*

### Bước 2: Kiểm tra HTTPS delivery host

Luồng HTTPS hiện tại là Nginx và Certbot trên EC2; runbook là `docs/aws-o4-domain-https.md`. Kiểm tra domain trỏ về Elastic IP của instance, Nginx lắng nghe port 80/443, HTTP redirect sang HTTPS, và hook gia hạn certificate đã được cài.

EC2 là origin hiện tại. Nginx terminate HTTPS, forward `/api` tới backend service và phục vụ frontend build. Hook gia hạn certificate được quản lý cùng cấu hình deploy.

![Bằng chứng delivery host](/fcj-workshop-template/images/5.12_2-ec2-instance-overview.png)

*Hình 5.13-2. EC2 delivery host của kiến trúc hiện tại.*

Ảnh EC2 là bằng chứng hạ tầng hỗ trợ; domain, certificate, security header và cơ chế renewal được mô tả trong runbook, không kết luận chỉ từ ảnh này.

### Bước 3: Ghi nhận quyết định bỏ CloudFront
- **Lưu ý kiến trúc:** repository ghi nhận CloudFront đã được bỏ vào ngày 27/11/2026. Vì vậy kiểm tra AWS cho thấy hiện không có CloudFront distribution, hosted zone hoặc ACM certificate đang hoạt động trong account/region đã kiểm tra; Workshop không khẳng định các tài nguyên này đang tồn tại.

Danh sách S3 bucket và cấu hình phân phối được ghi nhận từ phiên xác minh AWS. Điều này tránh trình bày thiết kế CloudFront cũ như kiến trúc đang triển khai.

## Checklist xác minh

1. Frontend và backend artifact nằm trong đúng S3 bucket.
2. Nginx/Certbot là luồng HTTPS hiện tại trên EC2.
3. Không mô tả CloudFront, ACM hoặc Route 53 là đang hoạt động khi console không có tài nguyên.
4. Các khẳng định HTTPS hiện tại phải dựa vào runbook domain/Nginx, không chỉ dựa vào ảnh S3.
