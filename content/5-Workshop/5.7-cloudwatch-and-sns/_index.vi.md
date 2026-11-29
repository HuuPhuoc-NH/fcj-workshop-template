---
title: "Thiết lập giám sát CloudWatch và SNS"
date: 2026-11-29
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

# Thiết lập giám sát CloudWatch và SNS

CloudWatch thu thập log API, log worker, metric ứng dụng, tín hiệu queue và tình trạng instance. Các alarm hữu ích gồm worker heartbeat, failed request, queue depth và health của hạ tầng.

SNS có thể thông báo cho nhóm khi alarm chuyển sang trạng thái ALARM. Ảnh notification phải che email, account ID và full resource identifier.

> **Vị trí chờ ảnh — `5.7-01-cloudwatch-log-group.png`**  
> Chụp log group hoặc event liên quan.

> **Vị trí chờ ảnh — `5.7-02-cloudwatch-sns-alarm.png`**  
> Chụp alarm và cấu hình thông báo an toàn.
