---
title: "Dọn dẹp"
date: 2026-11-29
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

# Dọn dẹp

Review artifact tạm, test job cũ, alarm không còn dùng và log theo quyết định lưu giữ của nhóm. Không xóa EC2, RDS, Cognito, S3, IAM/OIDC hoặc snapshot dùng chung khi chưa được xác nhận.

Rà soát cuối phải xác nhận ảnh đã che thông tin nhạy cảm, hai bản ngôn ngữ build thành công và chỉ các file worklog AWS cần thiết được commit.

> **Vị trí chờ ảnh — `5.11-01-resource-review.png`**  
> Chụp danh sách resource giữ lại ở chế độ chỉ đọc.

## Bài học

- Lựa chọn tiết kiệm chi phí cho demo khác với high availability production.
- Cần snapshot trước migration thay đổi schema.
- AI job qua queue giúp request web không bị treo.
- OIDC tránh dùng deployment key lâu dài.
- Monitoring và job state rõ ràng giúp điều tra lỗi dễ hơn.
