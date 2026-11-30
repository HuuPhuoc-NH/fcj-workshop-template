---
title: "GitHub OIDC và bằng chứng CI/CD"
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
aliases:
  - /5-workshop/5.14-github-oidc-cicd/
  - /vi/5-workshop/5.14-github-oidc-cicd/
---

Phần này ghi lại O6 và O7. GitHub Actions xác thực với AWS qua OIDC; backend/frontend deploy role được tách riêng và giới hạn quyền cho project.

Mục tiêu là loại bỏ AWS access key tĩnh khỏi CI/CD. Mỗi workflow nhận credential ngắn hạn qua GitHub OIDC và chỉ assume role cần thiết cho deployment đó.

| Kiểm soát | Nội dung cần kiểm tra | Bằng chứng |
| --- | --- | --- |
| Federation | GitHub OIDC provider tồn tại | Ảnh IAM identity provider |
| Least privilege | Backend/frontend role tách riêng và giới hạn theo repository | Ảnh IAM roles và trust policy |
| Delivery | Workflow chạy thành công trên `main` | Lịch sử GitHub Actions |
| Khôi phục | Frontend artifact trước đó vẫn còn | Workflow/runbook deploy |

## Bước 1: Kiểm tra nền tảng OIDC trust

Mở **IAM → Identity providers** và xác nhận `token.actions.githubusercontent.com`. Sau đó vào **IAM → Roles**, lọc theo `aem-`. Hai deploy role backend/frontend phải hiển thị GitHub OIDC là trusted entity; trust condition phải giới hạn đúng repository và nhánh `main`.

![GitHub OIDC provider](/fcj-workshop-template/images/5.14_1-oidc-provider.png)

*Hình 5.14-1. IAM identity providers hiển thị GitHub Actions OIDC provider.*

## Bước 2: Kiểm tra deploy role

Xác nhận hai role `aem-github-backend-deploy-role` và `aem-github-frontend-deploy-role`. Backend role chỉ cần quyền publish backend release và trigger luồng deploy đã ghi; frontend role cần quyền S3 delivery cùng các action deploy frontend.

![GitHub deployment roles](/fcj-workshop-template/images/5.14_2-iam-roles.png)

*Hình 5.14-2. IAM Roles được lọc theo prefix project, gồm hai deploy role.*

## Bước 3: Kiểm tra workflow deployment

Mở tab **Actions** của repository và kiểm tra các run mới nhất của CI, deploy backend và deploy frontend. Backend run thành công sẽ publish release tới EC2; frontend run thành công sẽ sync static build lên S3. Khi run lỗi, xem workflow log thay vì chỉ dựa vào dòng tổng quan màu xanh.

![Lịch sử GitHub Actions](/fcj-workshop-template/images/5.14_3-actions-runs.png)

*Hình 5.14-3. Lịch sử workflow GitHub Actions dùng để xác minh CI/CD.*

## Bước 4: Kiểm tra khả năng rollback

Xác nhận frontend workflow giữ lại artifact release trước đó thay vì xóa toàn bộ object cũ. Khi cần, có thể khôi phục object cuối cùng hoạt động ổn định trước khi thử deployment mới.

Tài liệu tham chiếu là `docs/aws-o6-github-oidc.md`, `docs/aws-o7-frontend-cicd.md` và `infra/deploy/`. Pipeline hiện tại không khẳng định có CloudFront invalidation vì CloudFront đã được bỏ khỏi kiến trúc hoạt động.

{{% notice tip %}}
Bằng chứng bao gồm cả identity và delivery: OIDC loại bỏ key dài hạn, trust policy giới hạn người được assume role, còn Actions history chứng minh workflow đã chạy xong.
{{% /notice %}}
