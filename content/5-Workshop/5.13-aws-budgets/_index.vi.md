---
title: "Kiểm soát chi phí bằng AWS Budgets ($200)"
date: 2026-11-29
weight: 13
chapter: false
pre: " <b> 5.13. </b> "
aliases:
  - /5-workshop/5.8-aws-budgets/
  - /vi/5-workshop/5.8-aws-budgets/
---

Trong phần này, chúng ta thiết lập **AWS Budgets** (`exammaker-200usd-budget`) theo chu kỳ quý với định mức cố định **$200.00/quý**, đo lường trên `Unblended costs` kèm **4 ngưỡng cảnh báo tự động** qua email để kiểm soát chặt chẽ chi phí toàn dự án.

---

## 1. Khởi tạo Cost Budget $200.00/quý

### Bước 1: Chọn loại ngân sách Cost Budget nâng cao

1. Mở **AWS Billing and Cost Management → Budgets → Create budget**.
2. Chọn `Customize (advanced)` → `Cost budget - Recommended`.

<img src="/fcj-workshop-template/images/5-Workshop/5.8-aws-budgets/16.png" alt="Chọn Customize advanced và Cost budget">

### Bước 2: Thiết lập tên ngân sách và định mức $200.00/quý

- **Budget name:** `exammaker-200usd-budget`
- **Period:** `Quarterly`
- **Budget renewal type:** `Recurring budget`
- **Budgeting method:** `Fixed`
- **Budgeted amount:** `$200.00`

<img src="/fcj-workshop-template/images/5-Workshop/5.8-aws-budgets/16.2.png" alt="Thiết lập ngân sách exammaker-200usd-budget $200 mỗi quý">

### Bước 3: Phạm vi toàn bộ dịch vụ và tổng hợp theo `Unblended costs`

- **Budget scope:** `All AWS services (Recommended)`
- **Aggregate costs by:** `Unblended costs` — đo lường trực tiếp chi phí gốc trước khi trừ AWS Credit để theo dõi chính xác tốc độ tiêu thụ thực tế.

<img src="/fcj-workshop-template/images/5-Workshop/5.8-aws-budgets/16.3.png" alt="Chọn phạm vi All AWS services và Unblended costs">

## 2. Cấu hình 4 ngưỡng cảnh báo ngân sách

### Thiết lập và xác nhận 4 ngưỡng cảnh báo email

Gắn **4 ngưỡng cảnh báo tự động gửi email** cho đội vận hành để phát hiện sớm dấu hiệu tăng chi phí bất thường:

1. **Actual cost > `50%`** (`$100.00`) — `Not exceeded`
2. **Actual cost > `80%`** (`$160.00`) — `Not exceeded`
3. **Actual cost > `100%`** (`$200.00`) — `Not exceeded`
4. **Forecasted cost > `80%`** (`$160.00`) — `Not exceeded`

<img src="/fcj-workshop-template/images/5-Workshop/5.8-aws-budgets/17.png" alt="Xác nhận 4 ngưỡng cảnh báo ở trạng thái Not exceeded">

## 3. Kiểm chứng bằng AWS CLI

```bash
# Chạy script nghiệm thu tự động cho AWS Budgets theo quý
./infra/budgets/verify-budgets.sh

# Hoặc kiểm tra Budget trực tiếp qua AWS CLI
aws budgets describe-budget \
  --account-id <YOUR_AWS_ACCOUNT_ID> \
  --budget-name exammaker-200usd-budget
```

> **Tip — Lưu ý FinOps: Vì sao cần dùng Unblended costs?**
>
> - Khi tài khoản có AWS Credit, chi phí sau khi trừ credit có thể hiển thị `$0` cho đến khi credit bị dùng hết.
> - Chọn **Unblended costs** giúp đo lường chi phí gốc thực tế ngay lập tức và kích hoạt cảnh báo sớm ở mốc **50% actual** và **80% forecasted**.
