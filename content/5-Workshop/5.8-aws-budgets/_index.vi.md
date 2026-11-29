---
title: "Kiểm soát chi phí bằng AWS Budgets ($200)"
date: 2026-11-29
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

# Kiểm soát chi phí bằng AWS Budgets ($200)

Workshop dùng AWS Budget để làm rõ giới hạn chi phí. Mức `$200` theo tháng là ngưỡng theo dõi cho account hoặc project scope; nó không đảm bảo tài khoản không thể vượt số tiền đó.

Nhóm cần review thời gian chạy EC2, RDS, S3 storage, request Bedrock, CloudWatch log và data transfer. Chỉ stop hoặc xóa resource tạm sau khi xác nhận đó không phải resource dùng chung.

> **Vị trí chờ ảnh — `5.8-01-aws-budget.png`**  
> Chụp số tiền budget và ngưỡng cảnh báo, che billing detail không cần thiết.
