---
title: "Thiết lập Amazon SQS và DLQ"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

# Thiết lập Amazon SQS và DLQ

API đưa các yêu cầu tạo câu hỏi AI dài vào SQS. Worker trên EC2 nhận message, gọi Bedrock, lưu câu hỏi nháp vào RDS và cập nhật trạng thái job.

Vòng đời bình thường là `Queued` → `Running` → `Succeeded`. Job lỗi sẽ retry; message vượt giới hạn retry được đưa vào dead-letter queue. Chỉ xóa message sau khi xử lý thành công.

> **Vị trí chờ ảnh — `5.5-01-sqs-dlq.png`**  
> Chụp tên queue và metric cần thiết, không để lộ message body.

> **Vị trí chờ ảnh — `5.5-02-job-completed.png`**  
> Chụp một test job không nhạy cảm đã hoàn thành.
