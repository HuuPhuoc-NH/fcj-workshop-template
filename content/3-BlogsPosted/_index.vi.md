---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Phần này liệt kê các bài viết kỹ thuật chuyên sâu và phân tích kiến trúc cloud đã được đăng trên cộng đồng [AWS Study Group - First Cloud Journey](https://www.facebook.com/groups/awsstudygroupfcj).

### 3.1. [Introducing AWS Continuum cho lỗ hổng mã nguồn](3.1-Blog1/)

- **Nguồn đăng ban đầu:** [AWS News Blog](https://aws.amazon.com/blogs/) (22/10/2026)
- **Tác giả:** Esra Kayabali (Principal Solutions Architect tại AWS)
- **Bằng chứng đăng cộng đồng:** [Xem bài đã đăng trên AWS Study Group Facebook](https://www.facebook.com/groups/awsstudygroupfcj)
- **Tóm tắt:** Bài viết phân tích kiến trúc AWS Continuum cho code vulnerabilities: kết hợp mã nguồn với ngữ cảnh AWS thực tế, xác thực khả năng khai thác trong môi trường cô lập, ưu tiên finding theo mức ảnh hưởng và hỗ trợ remediation qua pull request có người kiểm duyệt.

### 3.2. [When CloudFront Is Not Available: Fallback với S3, Systems Manager và EC2](3.2-Blog2/)

- **Tác giả:** AI Exam Maker Engineering Team (First Cloud AI Journey).
- **Bằng chứng đăng cộng đồng:** [Xem bài đã đăng trên AWS Study Group Facebook](https://www.facebook.com/groups/awsstudygroupfcj)
- **Tóm tắt:** Hướng dẫn pipeline fallback frontend tĩnh có kiểm soát theo luồng GitHub Actions → Amazon S3 → AWS Systems Manager → Amazon EC2 → Nginx khi CloudFront không khả dụng. Bài viết cũng trình bày GitHub OIDC không dùng key dài hạn, kiểm tra checksum SHA-256 và rollback bằng symlink `current`.

### 3.3. [Introducing AI Exam Maker: Tạo câu hỏi có hỗ trợ AI và quản lý đề thi trên AWS](3.3-Blog3/)

- **Tác giả:** AI Exam Maker Engineering Team (First Cloud AI Journey).
- **Bằng chứng đăng cộng đồng:** [Xem bài đã đăng trên AWS Study Group Facebook](https://www.facebook.com/groups/awsstudygroupfcj)
- **Tóm tắt:** Phân tích kiến trúc AI Exam Maker trên AWS, gồm Cognito, S3, EC2 API/worker, RDS PostgreSQL, SQS/DLQ cho AI job bất đồng bộ, Bedrock, CloudWatch/SNS và quy trình phê duyệt đề thi theo bộ môn trong ngân sách dự án 200 USD.
