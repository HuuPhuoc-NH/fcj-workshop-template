---
title: "Kiểm thử, Đo lường và Demo"
date: 2026-11-29
weight: 14
chapter: false
pre: " <b> 5.14. </b> "
aliases:
  - /5-workshop/5.10-testing-and-demo/
  - /vi/5-workshop/5.10-testing-and-demo/
---

Phần này trình bày quy trình kiểm thử tự động toàn bộ hạ tầng AWS (từ `5.3` đến `5.9`), kiểm tra luồng hoạt động thực tế qua **CloudWatch Logs / Metrics / Alarms**, ghi nhận các bài học **Troubleshooting** và cung cấp minh chứng sản phẩm chạy thực tế (**Live Demo**).

---

## 1. Nghiệm thu tự động toàn bộ hạ tầng qua CLI

Chạy chuỗi 7 script kiểm chứng từ thư mục gốc mã nguồn hoặc AWS CloudShell để xác nhận **Cognito, RDS, SQS, SSM, CloudWatch, Budgets và IAM/S3 CD** đều trả về **`PASSED`**:

```bash
./infra/cognito/verify-cognito.sh && \
./infra/rds/verify-rds.sh && \
./infra/sqs/verify-sqs.sh && \
./infra/ssm/verify-ssm.sh && \
./infra/cloudwatch/verify-cloudwatch.sh && \
./infra/budgets/verify-budgets.sh && \
./infra/deploy/verify-backend-cd.sh
```

## 2. Kiểm thử luồng nghiệp vụ và đo lường giám sát

### A. Kiểm thử xác thực và phân quyền RBAC (Cognito → API)

1. Truy cập `https://app.khaothiai.xyz/` và đăng nhập bằng tài khoản `teacher` qua Cognito Managed Login (PKCE).
2. Kiểm tra sức khỏe API và việc từ chối request không xác thực:

```bash
# Kiểm tra Health Endpoint của Backend API
curl -i https://app.khaothiai.xyz/api/health

# Kiểm thử request không có JWT (kỳ vọng HTTP 401 Unauthorized)
curl -i https://app.khaothiai.xyz/api/exams
```

### B. Kiểm thử luồng sinh câu hỏi AI bất đồng bộ và kịch bản lỗi

1. **Luồng chuẩn (Happy Path):** Giáo viên gửi yêu cầu sinh 5 câu hỏi trắc nghiệm → API trả về `202 Accepted` ngay lập tức → job đi vào **`exammaker-dev-ai-jobs`** → Worker nhận job bằng Long Polling (`20s`), gọi **Amazon Bedrock** và ghi kết quả vào **`exammaker-dev-pg`** (`exammaker`).
2. **Kịch bản lỗi và quota:**
   - Gửi quá **5 requests/phút** (`AiRateLimit`): Backend trả về **`429 Too Many Requests`** để bảo vệ quota Bedrock.
   - Nếu job lỗi **3 lần liên tiếp**, SQS Redrive Policy đẩy message vào **`exammaker-dev-ai-jobs-dlq`**, đồng thời CloudWatch Alarm **`exammaker-dev-sqs-dlq-depth`** gửi email cảnh báo qua SNS Topic **`exammaker-dev-alerts`**.
3. **Kiểm tra Logs và Metrics trên CloudWatch:**
   - Mở **CloudWatch → Log groups → `/exammaker/dev/app`** để kiểm tra structured JSON telemetry từ API và Worker.
   - Mở **CloudWatch → Alarms** xác nhận toàn bộ **10/10 alarm** ở trạng thái xanh **`OK`**.

## 3. Minh chứng sản phẩm chạy thực tế (Live Demo và Video)

- **Đường dẫn sản phẩm thực tế:** [https://app.khaothiai.xyz/](https://app.khaothiai.xyz/)
- **Video Demo:** *(Cập nhật link YouTube hoặc Google Drive quay toàn bộ demo end-to-end của nhóm trước khi nộp FCAJ Portal.)*

{{% notice warning %}}
**Lưu ý tiêu chuẩn FCAJ:** Đảm bảo Live Demo URL hoạt động hoặc đính kèm video toàn bộ luồng (đăng nhập Cognito → sinh câu hỏi AI bất đồng bộ qua SQS/Bedrock → kiểm tra log và alarm CloudWatch) trước khi review cuối.
{{% /notice %}}

## 4. Khó khăn gặp phải và bài học xử lý sự cố

| Vấn đề gặp phải | Nguyên nhân gốc rễ | Giải pháp đã áp dụng |
| :--- | :--- | :--- |
| **`redirect_mismatch` khi đăng nhập Cognito SPA** | Next.js Static Export dùng `trailingSlash: true`, trong khi Callback URL Cognito ban đầu thiếu dấu `/` cuối. | Chuẩn hóa Callback URL thành `.../auth/callback/` trên App Client `exammaker-dev-spa`. |
| **HTTP timeout khi sinh AI đồng bộ** | Gọi trực tiếp Amazon Bedrock mất 15–45 giây, làm nghẽn API thread và timeout trình duyệt. | Tách luồng qua **Amazon SQS** (`Visibility timeout = 300s`, `Long Polling = 20s`) và **DLQ** (`maxReceiveCount = 3`). |
| **AWS Budgets hiển thị `$0` dù đang có usage** | Lọc chi phí sau khi trừ credit che mất burn rate thực tế cho đến khi AWS Credit cạn. | Chuyển sang tổng hợp theo **`Unblended costs`** với 4 ngưỡng email (`50%`, `80%`, `100%`, `Forecasted 80%`). |
| **Rủi ro lộ DB secret và SSH key trên EC2** | SSH key truyền thống và file `.env` cục bộ làm tăng nguy cơ rò rỉ credential. | Dùng **SSM Session Manager** (đóng port 22), GitHub **OIDC** và tách `/exammaker-ops/dev/*` trong SSM Parameter Store. |
