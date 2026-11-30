---
title: "GitHub OIDC và bằng chứng CI/CD"
weight: 15
chapter: false
pre: " <b> 5.15. </b> "
---

# GitHub OIDC và bằng chứng CI/CD

Phần này ghi lại O6 và O7. GitHub Actions xác thực với AWS qua OIDC; các deploy role backend/frontend được tách riêng và giới hạn quyền cho project.

- **OIDC provider:** `token.actions.githubusercontent.com` được cấu hình là OpenID Connect identity provider.
- **Deploy role:** `aem-github-backend-deploy-role` và `aem-github-frontend-deploy-role` tin cậy GitHub OIDC và giới hạn subject theo repository/nhánh `main`.
- **Kết quả CI/CD:** lịch sử GitHub Actions có các run CI, deploy backend và deploy frontend thành công trên `main`.
- **Rollback:** frontend workflow giữ artifact S3 trước đó để có thể khôi phục release mà không dùng AWS access key dài hạn.

Tài liệu tham chiếu là `docs/aws-o6-github-oidc.md`, `docs/aws-o7-frontend-cicd.md` và `infra/deploy/`. Pipeline hiện tại không còn khẳng định có bước CloudFront invalidation vì CloudFront đã được bỏ khỏi kiến trúc hoạt động.
