---
title: "Thiết lập Amazon SQS và DLQ"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
aliases:
  - /5-workshop/5.5-sqs-and-dlq/
  - /vi/5-workshop/5.5-sqs-and-dlq/
---

Trong phần này, chúng ta thiết lập xử lý bất đồng bộ bằng **Amazon SQS** cho các job tạo và kiểm tra câu hỏi AI (15–45 giây mỗi job). Hệ thống gồm **Dead-Letter Queue** (`exammaker-dev-ai-jobs-dlq`) và **Main Queue** (`exammaker-dev-ai-jobs`) với **visibility timeout 300 giây**, **Long Polling 20 giây** và **Redrive Policy** (`maxReceiveCount = 3`).

---

## 1. Tạo Dead-Letter Queue (DLQ)

### Tạo Dead-Letter Queue (`exammaker-dev-ai-jobs-dlq`) trước

1. Mở **Amazon SQS** tại `ap-southeast-1` → bấm **Create queue**.
2. Cấu hình queue:

   - **Type:** `Standard`
   - **Name:** `exammaker-dev-ai-jobs-dlq`
   - **Visibility timeout:** `30` giây
   - **Message retention period:** `14` ngày (giữ payload của job lỗi đủ lâu để phân tích nguyên nhân).
   - **Delivery delay:** `0` giây
   - **Maximum message size:** `256` KiB
   - **Receive message wait time:** `0` giây
   - **Encryption:** `Enabled` — `Amazon SQS key (SSE-SQS)` ($0).

<img src="/fcj-workshop-template/images/5-Workshop/5.5-sqs-and-dlq/sample-8.png" alt="Tạo Dead-Letter Queue">

3. Bấm **Create queue**.

---

## 2. Tạo Main Queue

### Tạo Main Queue (`exammaker-dev-ai-jobs`) với Long Polling và Redrive Policy

1. Trong **Amazon SQS**, bấm **Create queue**.
2. Cấu hình tối ưu cho Amazon Bedrock AI Worker:

   - **Type:** `Standard`
   - **Name:** `exammaker-dev-ai-jobs`
   - **Visibility timeout:** `300` giây (5 phút) — lớn hơn thời gian chạy tối đa của Worker để SQS không gửi lại job đang xử lý.
   - **Message retention period:** `4` ngày
   - **Delivery delay:** `0` giây
   - **Maximum message size:** `256` KiB
   - **Receive message wait time (Long Polling):** `20` giây — giảm khoảng 99% request polling rỗng và vẫn nằm trong 1 triệu request miễn phí mỗi tháng.
   - **Encryption:** `Amazon SQS key (SSE-SQS)` ($0).
   - **Dead-letter queue (Redrive policy):** gắn `exammaker-dev-ai-jobs-dlq` với **Maximum receives = `3`**.

<img src="/fcj-workshop-template/images/5-Workshop/5.5-sqs-and-dlq/sample-9.png" alt="Tạo Main Queue">

3. Bấm **Create queue**.

---

## 3. Kiểm tra 2 SQS Queue

### Xác nhận 2 Queue đã được tạo và đang sạch

Kiểm tra **Amazon SQS** → **Queues** để xác nhận cả hai queue (`exammaker-dev-ai-jobs` và `exammaker-dev-ai-jobs-dlq`) đã được tạo và đang sạch (`Messages available = 0`, `Messages in flight = 0`).

<img src="/fcj-workshop-template/images/5-Workshop/5.5-sqs-and-dlq/sample-10.png" alt="Kiểm tra hai SQS queue">

---

## 4. Kiểm tra bằng AWS CLI

```bash
# Chạy script kiểm tra tự động SQS và DLQ
./infra/sqs/verify-sqs.sh

# Hoặc liệt kê các queue của project bằng AWS CLI
aws sqs list-queues --queue-name-prefix exammaker-dev --region ap-southeast-1
```

> **Mẹo — Lý do về độ tin cậy và chi phí**
>
> - **Visibility timeout = 300 giây** lớn hơn thời gian chạy job Bedrock (15–45 giây), giúp tránh chạy đồng thời trùng cùng một AI job.
> - **Long Polling (`ReceiveMessageWaitTimeSeconds = 20`)** giảm khoảng 99% request polling rỗng, giúp SQS nằm trong mức **1 triệu request miễn phí mỗi tháng**.

