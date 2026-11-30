---
title: "Thiết lập giám sát CloudWatch và SNS"
date: 2026-11-29
weight: 12
chapter: false
pre: " <b> 5.12. </b> "
aliases:
  - /5-workshop/5.7-cloudwatch-and-sns/
  - /vi/5-workshop/5.7-cloudwatch-and-sns/
---

Trong phần này, chúng ta xây dựng hệ thống giám sát và cảnh báo chủ động với chi phí **$0/tháng** (nằm trong AWS Free Tier): SNS Topic `exammaker-dev-alerts`, CloudWatch Log Group lưu 7 ngày `/exammaker/dev/app` với 4 Metric Filter, và đúng **10/10 Standard CloudWatch Alarm**.

---

## 1. Tạo SNS Topic và đăng ký email

### Bước 1: Tạo SNS Topic `exammaker-dev-alerts`

1. Mở **Amazon SNS** tại `ap-southeast-1` → **Topics** → **Create topic**.
2. Cấu hình **Type: Standard**, **Name: `exammaker-dev-alerts`**, **Display name: `ExamMakerAlert`** (message tối đa 256 KiB).
3. Nhấn **Create topic**.

<img src="/fcj-workshop-template/images/5-Workshop/5.7-cloudwatch-and-sns/13.png" alt="Tạo SNS topic exammaker-dev-alerts">

### Bước 2: Đăng ký email nhóm vận hành

1. Trong topic `exammaker-dev-alerts`, nhấn **Create subscription**.
2. Chọn **Protocol: Email** và nhập địa chỉ email nhóm kỹ thuật (4 subscriber).
3. Nhấn **Confirm subscription** trong từng email để subscription chuyển sang **Confirmed**.

<img src="/fcj-workshop-template/images/5-Workshop/5.7-cloudwatch-and-sns/13.2.png" alt="Đăng ký email nhóm vận hành vào SNS topic">

## 2. Tạo Log Group 7 ngày và Metric Filter

### Bước 1: Tạo Log Group `/exammaker/dev/app` với retention 7 ngày

1. Mở **Amazon CloudWatch** → **Logs** → **Log groups** → **Create log group**.
2. Chọn **Log group name: `/exammaker/dev/app`**, **Retention: `1 week (7 days)`**, **Log class: Standard**.

Retention 7 ngày giúp dung lượng log dưới giới hạn miễn phí 5 GB.

<img src="/fcj-workshop-template/images/5-Workshop/5.7-cloudwatch-and-sns/14.png" alt="Tạo CloudWatch log group với retention 7 ngày">

### Bước 2: Tạo 4 Metric Filter trong namespace `ExamMaker/Dev`

Trong `/exammaker/dev/app`, mở **Metric filters** → **Create metric filter** để tạo 4 metric (`Metric value = 1`, `Unit = Count`):

1. `Api5xxCount` — theo dõi lỗi HTTP 5xx từ backend API.
2. `WorkerHeartbeat` — xác nhận AI Worker nền vẫn hoạt động.
3. `StuckRunningJobs` — phát hiện job bị kẹt ở trạng thái `Running`.
4. `WorkerErrorCount` — đếm exception chưa xử lý khi Worker gọi Bedrock/RDS.

<img src="/fcj-workshop-template/images/5-Workshop/5.7-cloudwatch-and-sns/14.2.png" alt="Tạo CloudWatch metric filter trong namespace ExamMaker/Dev">

## 3. Cấu hình và xác minh 10 CloudWatch Alarm

### Bộ đầy đủ 10/10 Standard CloudWatch Alarm (`Period = 300s` — Free Tier $0)

Tất cả 10 alarm gửi thông báo đến `exammaker-dev-alerts` và có trạng thái **100% OK**:

1. `exammaker-dev-worker-heartbeat`: `< 1` trong 5 phút.
2. `exammaker-dev-worker-errors`: `>= 3` lỗi trong 5 phút.
3. `exammaker-dev-api-5xx`: `>= 5` phản hồi HTTP 5xx trong 5 phút.
4. `exammaker-dev-ebs-stalled-io`: `> 0` I/O bị đình trệ trên root EBS.
5. `exammaker-dev-worker-stuck-jobs`: `> 0` job bị kẹt trong 5 phút.
6. `exammaker-dev-rds-connections-high`: `> 50` kết nối database.
7. `exammaker-dev-sqs-dlq-depth`: `> 0` message trong Dead-Letter Queue.
8. `exammaker-dev-sqs-oldest-msg`: tuổi message cũ nhất `> 600s`.
9. `exammaker-dev-ec2-cpu-high`: CPU `> 80%` trong 10 phút.
10. `exammaker-dev-rds-storage-low`: dung lượng trống `< 2 GB`.

<img src="/fcj-workshop-template/images/5-Workshop/5.7-cloudwatch-and-sns/15.png" alt="Xác minh 10 CloudWatch alarm ở trạng thái OK">

## 4. Xác minh bằng AWS CLI

```bash
# Chạy script xác minh SNS, Log Group, 4 Metric Filter và 10 Alarm
./infra/cloudwatch/verify-cloudwatch.sh

# Hoặc kiểm tra trực tiếp 10 CloudWatch Alarm
aws cloudwatch describe-alarms \
  --alarm-name-prefix exammaker-dev- \
  --region ap-southeast-1 \
  --query 'MetricAlarms[*].{Name:AlarmName,State:StateValue}' \
  --output table
```

> **Tip — Tối ưu vận hành $/tháng trong Free Tier:**
>
> - Retention log **7 ngày** cho `/exammaker/dev/app` giúp dung lượng log dưới giới hạn miễn phí 5 GB.
> - Tạo đúng **10/10 Standard Alarm** (`Period = 300s`) để tận dụng 10 alarm CloudWatch miễn phí, bao phủ API 5xx, Worker Heartbeat, Stuck Jobs, EC2 CPU, EBS I/O, RDS và SQS DLQ.
