---
title : "Kiểm soát Chi phí với AWS Budgets ($200/Quý)"
weight : 12
chapter : false
pre : " <b> 5.12. </b> "
aliases:
  - "/vi/5-workshop/5.12-section/"
  - "/vi/5-workshop/5.13-aws-budgets/"
---

Ở bước cấu hình AWS cuối cùng (`5.12`), chúng ta thiết lập hàng rào quản trị tài chính **AWS Budgets** (`exammaker-200usd-budget`) theo chu kỳ quý với định mức cố định **\$200.00/Quý**, đo lường trực tiếp trên `Unblended costs` kèm **4 ngưỡng cảnh báo tự động** qua email để kiểm soát chặt chẽ chi phí của toàn bộ các dịch vụ đã triển khai từ `5.3` đến `5.11`.

---

### 1. Khởi tạo Cost Budget \$200.00/Quý

#### Bước 1: Chọn loại ngân sách Cost Budget nâng cao

1. Mở **AWS Billing and Cost Management → Budgets → Create budget**.
2. Chọn `Customize (advanced)` → `Cost budget - Recommended`.

![Chọn Customize advanced và Cost budget]({{< relurl "images/workshop-evidence/5.12-aws-budgets/01-select-customize-advanced-and-cost-budget.png" >}})

#### Bước 2: Thiết lập tên ngân sách & Định mức \$200.00/Quý

* *Budget name:* `exammaker-200usd-budget`
* *Period:* `Quarterly` (Theo quý — do AWS Budgets chỉ hỗ trợ các chu kỳ chuẩn `Daily`/`Monthly`/`Quarterly`/`Annually` mà không có chu kỳ 2 tháng, nên chọn `Quarterly` để gom toàn bộ giai đoạn 2 tháng phát triển & demo của dự án vào chung một chu kỳ ngân sách \$200.00 duy nhất)
* *Budget renewal type:* `Recurring budget`
* *Budgeting method:* `Fixed`
* *Budgeted amount:* `\$200.00`

![Thiết lập tên exammaker-200usd-budget và định mức $200.00/Quý]({{< relurl "images/workshop-evidence/5.12-aws-budgets/02-configure-exammaker-200usd-budget-with-200-00-quarterly-ceiling.png" >}})

#### Bước 3: Phạm vi toàn bộ dịch vụ & Tổng hợp theo `Unblended costs`

* *Budget scope:* `All AWS services (Recommended)`
* *Aggregate costs by:* `Unblended costs` (đo lường trực tiếp trên chi phí gốc phát sinh trước khi trừ AWS Credit để theo dõi chính xác tốc độ tiêu thụ thực tế).

![Chọn phạm vi All AWS services và Unblended costs]({{< relurl "images/workshop-evidence/5.12-aws-budgets/03-select-all-aws-services-scope-and-unblended-costs-aggregation.png" >}})

---

### 2. Cấu hình 4 Ngưỡng Cảnh báo Ngân sách

#### Thiết lập & Xác nhận 4 Ngưỡng Cảnh báo (`Alert thresholds`)

Gắn **4 ngưỡng cảnh báo tự động gửi email** cho đội vận hành để phát hiện sớm mọi dấu hiệu tăng chi phí bất thường:

1. **Actual cost > `50%`** (`\$100.00`) — trạng thái `Not exceeded`
2. **Actual cost > `80%`** (`\$160.00`) — trạng thái `Not exceeded`
3. **Actual cost > `100%`** (`\$200.00`) — trạng thái `Not exceeded`
4. **Forecasted cost > `80%`** (`\$160.00`) — trạng thái `Not exceeded`

![Xác nhận 4 ngưỡng cảnh báo trên exammaker-200usd-budget ở trạng thái Not exceeded]({{< relurl "images/workshop-evidence/5.12-aws-budgets/04-verify-4-budget-alert-thresholds-in-not-exceeded-state.png" >}})

---

### 3. Kiểm chứng bằng AWS CLI

```bash
# Chạy script nghiệm thu tự động cho AWS Budgets $200/Quý
./infra/budgets/verify-budgets.sh

# Hoặc kiểm tra thông tin Budget trực tiếp qua AWS CLI
aws budgets describe-budget \
  --account-id <AWS_ACCOUNT_ID> \
  --budget-name exammaker-200usd-budget \
  --query 'Budget.{Name:BudgetName,TimeUnit:TimeUnit,Amount:BudgetLimit.Amount,Unit:BudgetLimit.Unit,IncludeCredit:CostTypes.IncludeCredit}'
```

{{% notice tip %}}
**Lưu ý FinOps — Tại sao bắt buộc chọn `Unblended costs`?**
- Khi tài khoản có sẵn AWS Credit, nếu lọc theo chi phí đã trừ Credit (Net Amortized / After Credits), bảng Budgets sẽ luôn báo `\$0` cho đến khi cạn sạch Credit.
- Chọn **`Unblended costs`** giúp đo lường trực tiếp chi phí gốc phát sinh theo dữ liệu Billing có độ trễ, kích hoạt cảnh báo sớm ngay từ mốc **50% (\$100.00)** thực tế và **Forecasted 80% (\$160.00)** dự báo.
{{% /notice %}}

**Phạm vi ngân sách:** credit 200 USD là khoản dành cho phát triển/demo, không tự được cấp lại khi recurring budget sang quý mới. Kiểm tra kỳ ngân sách bao phủ đúng thời gian thực hiện; hai tháng có thể đi qua hai quý. Đặt `CostTypes.IncludeCredit=false` và `IncludeRefund=false` như `infra/budgets/setup-budgets.sh`, không chỉ chọn nhãn `Unblended costs`. Billing và forecast có độ trễ; budget chỉ gửi cảnh báo, không tự dừng dịch vụ. API/worker vẫn cần quota và trần token.
