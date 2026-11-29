---
draft: true
title: "AI worker và xử lý bất đồng bộ"
date: 2026-11-29
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

# AI worker và xử lý bất đồng bộ

## Vì sao cần queue

Sinh câu hỏi bằng model AI có thể lâu hơn một API request bình thường. Vì vậy API ghi nhận job và đưa message vào SQS thay vì chờ Bedrock xử lý ngay trong request của người dùng.

## Vòng đời job

Ứng dụng nên thể hiện vòng đời rõ ràng:

`Queued` → `Running` → `Succeeded`

Nếu xử lý lỗi, job chuyển sang `Failed` và message có thể được retry theo chính sách của worker. Dead-letter queue được dùng khi message vượt quá số lần retry cho phép.

> **Vị trí chờ ảnh — `5.8-01-sqs-queue-dlq.png`**  
> Chụp queue chính và DLQ cùng metric cần thiết. Không để lộ message body có dữ liệu người dùng.

## Các bước của worker

1. Nhận message từ SQS.
2. Kiểm tra job identifier và tham số.
3. Đổi trạng thái job sang `Running`.
4. Gọi model Amazon Bedrock đã được cho phép.
5. Kiểm tra và chuẩn hóa response.
6. Lưu câu hỏi nháp và metadata vào RDS.
7. Đổi job thành `Succeeded`, hoặc ghi lỗi và đổi thành `Failed`.
8. Chỉ xóa message sau khi xử lý thành công.

Worker cần đủ idempotent để retry an toàn. Việc message được giao lại không được tạo bản ghi cuối trùng lặp.

> **Vị trí chờ ảnh — `5.8-02-worker-running.png`**  
> Chụp worker service/process đang chạy trên EC2 hoặc operational log đã xóa dữ liệu nhạy cảm.

> **Vị trí chờ ảnh — `5.8-03-ai-job-completed.png`**  
> Chụp test job chuyển từ queued/running sang completed. Dùng dữ liệu thử nghiệm không nhạy cảm.

## Danh sách bằng chứng cần chụp

- [ ] Queue SQS chính.
- [ ] DLQ hoặc retry configuration.
- [ ] Worker đang chạy.
- [ ] Job hoàn thành và có kết quả lưu lại.
- [ ] Không lộ message body, prompt có dữ liệu cá nhân, credential hoặc token.
