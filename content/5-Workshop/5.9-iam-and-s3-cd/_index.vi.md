---
title: "IAM Roles và S3 Artifact Bucket"
date: 2026-11-29
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

# IAM Roles và S3 Artifact Bucket

EC2 instance profile chỉ cấp quyền cần thiết cho API và worker. GitHub Actions dùng OIDC provider cùng các deployment role riêng cho frontend/backend. Trust policy giới hạn repository, branch và workflow.

S3 lưu frontend release và backend artifact. Bucket chỉ nên cho deployment role và runtime component cần thiết truy cập. Không dùng access key lâu dài trong workflow.

> **Vị trí chờ ảnh — `5.9-01-iam-oidc-trust.png`**  
> Chụp trust condition đã che account ID và secret.

> **Vị trí chờ ảnh — `5.9-02-s3-artifact-bucket.png`**  
> Chụp bucket và danh sách artifact, không để lộ file riêng tư.
