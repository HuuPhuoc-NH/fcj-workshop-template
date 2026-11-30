---
title: "GitHub OIDC và bằng chứng CI/CD"
weight: 15
chapter: false
pre: " <b> 5.15. </b> "
---

Phần này ghi lại O6 và O7. GitHub Actions xác thực với AWS qua OIDC; các deploy role backend/frontend được tách riêng và giới hạn quyền cho project.

Mục tiêu là loại bỏ AWS access key tĩnh khỏi CI/CD. Mỗi workflow nhận credential ngắn hạn qua GitHub OIDC và chỉ assume role cần thiết cho deployment đó.

## Bước 1: Kiểm tra nền tảng OIDC trust

- **OIDC provider:** `token.actions.githubusercontent.com` được cấu hình là OpenID Connect identity provider.
- **Deploy role:** `aem-github-backend-deploy-role` và `aem-github-frontend-deploy-role` tin cậy GitHub OIDC và giới hạn subject theo repository/nhánh `main`.
- **Kết quả CI/CD:** lịch sử GitHub Actions có các run CI, deploy backend và deploy frontend thành công trên `main`.
- **Rollback:** frontend workflow giữ artifact S3 trước đó để có thể khôi phục release mà không dùng AWS access key dài hạn.

Mở **IAM → Identity providers** để xác nhận provider, sau đó vào **IAM → Roles** và lọc `aem-`. Hai deploy role GitHub phải hiển thị GitHub OIDC provider là trusted entity. Trust policy cần giới hạn repository và nhánh `main`.

![GitHub OIDC provider](/fcj-workshop-template/images/5.15_1-oidc-provider.png)

*Hình 5.15-1. IAM identity providers hiển thị GitHub Actions OIDC provider.*

![GitHub deployment roles](/fcj-workshop-template/images/5.15_2-iam-roles.png)

*Hình 5.15-2. IAM Roles được lọc theo prefix project, gồm backend và frontend deploy role.*

![Bằng chứng repository và hạ tầng](/fcj-workshop-template/images/5.12_7-github-docs.png)

*Hình 5.15-3. Bố cục repository và tài liệu hỗ trợ deploy role.*

## Bước 2: Kiểm tra workflow deployment

Mở tab **Actions** của repository và kiểm tra run mới nhất của `CI`, `Deploy backend` và `Deploy frontend`. Backend run thành công sẽ publish release tới EC2; frontend run thành công sẽ sync static artifact lên S3. Workflow giữ artifact trước đó để rollback.

Tài liệu tham chiếu là `docs/aws-o6-github-oidc.md`, `docs/aws-o7-frontend-cicd.md` và `infra/deploy/`. Pipeline hiện tại không còn khẳng định có bước CloudFront invalidation vì CloudFront đã được bỏ khỏi kiến trúc hoạt động.

![Lịch sử GitHub Actions](/fcj-workshop-template/images/5.15_3-actions-runs.png)

*Hình 5.15-4. Lịch sử workflow GitHub Actions dùng để xác minh CI/CD.*

{{% notice tip %}}
Bằng chứng bao gồm cả identity và delivery: OIDC loại bỏ key dài hạn, trust policy giới hạn người được assume role, còn Actions history chứng minh workflow đã chạy xong.
{{% /notice %}}
