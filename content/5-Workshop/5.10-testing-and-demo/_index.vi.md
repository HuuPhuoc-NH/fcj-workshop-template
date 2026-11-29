---
title: "Kiểm thử, xác thực và demo"
date: 2026-11-29
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

# Kiểm thử, xác thực và demo

Kiểm tra deployment theo từng lớp: workflow result, frontend asset, Cognito sign-in, authenticated API, database connectivity, AI job, kết quả worker và tín hiệu monitoring. Dùng dữ liệu test không nhạy cảm.

Nếu release lỗi, giữ release frontend trước đó, bảo toàn log và thực hiện quyết định rollback của nhóm. Không ghi rollback đã test nếu chưa thực sự test an toàn.

> **Vị trí chờ ảnh — `5.10-01-github-actions-green.png`**  
> Chụp deployment workflow thành công.

> **Vị trí chờ ảnh — `5.10-02-application-demo.png`**  
> Chụp ứng dụng đang chạy và một thao tác đại diện thành công.

> **Vị trí chờ ảnh — `5.10-03-health-and-monitoring.png`**  
> Chụp health/auth check và CloudWatch signal nhưng không có token.
