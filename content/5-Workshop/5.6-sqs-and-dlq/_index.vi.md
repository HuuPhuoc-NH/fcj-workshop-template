---
title : "Thiết lập Hàng đợi Amazon SQS & Dead-Letter Queue"
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
aliases:
  - "/vi/5-workshop/5.6-section/"
---

Trong phần này, chúng ta thiết lập kiến trúc xử lý bất đồng bộ bằng **Amazon SQS** cho các tác vụ sinh câu hỏi và thẩm định đáp án bằng AI (kéo dài 15–45 giây), bao gồm hàng đợi thư chết **Dead-Letter Queue** (`exammaker-dev-ai-jobs-dlq`) phải được khởi tạo trước, sau đó tạo hàng đợi chính (`exammaker-dev-ai-jobs`) với **Visibility timeout 300 giây**, **Long Polling 20 giây** và **Redrive Policy (`maxReceiveCount = 3`)**.

---

### 1. Khởi tạo Hàng đợi Thư chết (DLQ) Trước

#### Tạo Dead-Letter Queue (`exammaker-dev-ai-jobs-dlq`)

Do hàng đợi chính cần tham chiếu đến ARN của DLQ trong cấu hình Redrive Policy, bắt buộc phải tạo `exammaker-dev-ai-jobs-dlq` trước:

1. Mở **Amazon SQS** tại region `ap-southeast-1` → bấm **Create queue**.
2. Cấu hình các thông số:
  * *Type:* `Standard`
  * *Name:* `exammaker-dev-ai-jobs-dlq`
  * *Visibility timeout:* `30` Seconds
  * *Message retention period:* `14` Days (`1,209,600` giây — lưu giữ tối đa các job lỗi để đội kỹ thuật phân tích nguyên nhân gốc rễ)
  * *Delivery delay:* `0` Seconds
  * *Maximum message size:* `256` KiB
  * *Receive message wait time:* `0` Seconds khi tạo ban đầu (được script `setup-sqs.sh` đồng bộ lên `20` Seconds Long Polling trên môi trường vận hành)
  * *Encryption:* `Enabled` — `Amazon SQS key (SSE-SQS)` (**\$0**).
3. Bấm **Create queue**.

![Khởi tạo Dead-Letter Queue exammaker-dev-ai-jobs-dlq]({{< relurl "images/workshop-evidence/5.6-sqs-and-dlq/01-create-dead-letter-queue-exammaker-dev-ai-jobs-dlq.png" >}})

---

### 2. Khởi tạo Hàng đợi Chính (Main Queue)

#### Tạo Main Queue (`exammaker-dev-ai-jobs`) kèm Long Polling 20s & Redrive Policy

1. Trong **Amazon SQS**, bấm **Create queue**.
2. Thiết lập cấu hình tối ưu cho tiến trình `.NET 10 Worker` gọi Amazon Bedrock:
  * *Type:* `Standard`
  * *Name:* `exammaker-dev-ai-jobs`
  * *Visibility timeout:* `300` giây ban đầu; heartbeat gia hạn lease trong DB và visibility trên SQS.
  * *Message retention period:* `4` Days (`345,600` giây)
  * *Delivery delay:* `0` Seconds
  * *Maximum message size:* `256` KiB
  * *Receive message wait time (Long Polling):* `20` giây; giảm receive rỗng tùy tải thực tế.
  * *Encryption:* `Amazon SQS key (SSE-SQS)` (**\$0**).
  * *Dead-letter queue (Redrive policy):* `Enabled` → chọn `exammaker-dev-ai-jobs-dlq` với **Maximum receives = `3`**.
3. Bấm **Create queue** và ghi lại **Queue URL** để nạp vào SSM Parameter Store ở Mục 5.8.

![Khởi tạo Main Queue exammaker-dev-ai-jobs với Visibility timeout 300s và Long Polling 20s]({{< relurl "images/workshop-evidence/5.6-sqs-and-dlq/02-create-main-queue-exammaker-dev-ai-jobs-with-300s-visibility-timeout-and.png" >}})

---

### 3. Kiểm tra Kết quả 2 Hàng đợi SQS

#### Xác nhận danh sách `Queues (2)` sẵn sàng tiếp nhận AI Jobs

Kiểm tra màn hình tổng quan **Amazon SQS → Queues** xác nhận đã có đủ **2 hàng đợi** (`exammaker-dev-ai-jobs` và `exammaker-dev-ai-jobs-dlq`) ở trạng thái sạch (`Messages available = 0`, `Messages in flight = 0`):

![Xác nhận danh sách 2 hàng đợi SQS sẵn sàng]({{< relurl "images/workshop-evidence/5.6-sqs-and-dlq/03-verify-both-sqs-queues-are-active-and-clean.png" >}})

---

### 4. Kiểm chứng bằng AWS CLI

```bash
# Chạy script nghiệm thu tự động cho SQS & DLQ
./infra/sqs/verify-sqs.sh

# Hoặc liệt kê và kiểm tra thuộc tính 2 hàng đợi của dự án
aws sqs list-queues --queue-name-prefix exammaker-dev --region ap-southeast-1
```

{{% notice tip %}}
**Độ tin cậy & Tối ưu Chi phí (Reliability & Cost Pillars):**
- Visibility ban đầu không bảo đảm xử lý đúng một lần. Worker dùng claim, fencing theo attempt, lease và heartbeat để xử lý tình huống giao lại.
- Long polling giảm yêu cầu rỗng; chi phí phụ thuộc lưu lượng và quyền lợi tài khoản.
{{% /notice %}}

Job gặp lỗi vĩnh viễn hoặc hết lượt thử có thể được ghi `Failed` rồi xóa message sau khi cập nhật DB thành công. DLQ chỉ nhận message tiếp tục bị giao lại mà chưa được xử lý/xóa theo redrive policy, không phải mọi job lỗi ba lần. Ví dụ console trong Workshop chọn **256 KiB (`262144` bytes)**; cần kiểm tra `MaximumMessageSize` thực tế vì script setup hiện không gán thuộc tính này. Tham số console không phải thời gian chạy tối đa của worker.
