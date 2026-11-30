---
title : "Quản trị Cấu hình Tập trung với SSM Parameter Store"
weight : 8
chapter : false
pre : " <b> 5.8. </b> "
aliases:
  - "/vi/5-workshop/5.8-section/"
---

Sau khi đã khởi tạo xong **S3 Buckets (`5.4`)**, **RDS PostgreSQL 16 (`5.5`)**, **SQS & DLQ (`5.6`)** và **Amazon Cognito (`5.7`)**, trong phần này chúng ta gom toàn bộ các thông số kết nối, URL, định danh và thông tin bí mật của các dịch vụ trên vào **AWS Systems Manager Parameter Store** ở phân tầng **Standard (\$0/tháng)** theo [`docs/runbooks/parameter-store.md`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/runbooks/parameter-store.md) — cam kết không hardcode secret trong mã nguồn và không lưu file `.env` chứa mật khẩu trên máy chủ EC2.

{{% notice info %}}
**Tại sao bước `5.8` đặt sau `5.4 → 5.7` và đứng trước `5.9 (EC2)`?**
Hệ thống Parameter Store cần lưu chính xác **Endpoint & mật khẩu của RDS (`5.5`)**, **Queue URL/ARN của SQS (`5.6`)**, **`UserPoolId` & `ClientId` của Cognito (`5.7`)** và **cấu hình Bedrock (`5.4`)**. Khi máy chủ **EC2 (`5.9`)** khởi chạy ứng dụng `.NET 10 API` và `.NET 10 Worker`, ứng dụng sẽ tự động đọc toàn bộ cấu hình từ nhánh `/exammaker/dev/*` vào `IConfiguration`.
{{% /notice %}}

---

### 1. Khởi tạo Tham số Cấu hình Chuẩn & Quy tắc Phân loại `String` vs `SecureString`

#### Quy tắc chọn kiểu dữ liệu (`Type`) trên Parameter Store

- **`SecureString` (mã hóa bằng KMS key mặc định `alias/aws/ssm` — \$0):** Bắt buộc áp dụng cho **3 tham số chứa mật khẩu hoặc bí mật** gồm `/exammaker/dev/ConnectionStrings/ExamMaker` (chuỗi kết nối PostgreSQL chứa password), `/exammaker-ops/dev/Rds/MasterPassword` và `/exammaker-ops/dev/Origin/VerifySecret`.
- **`String`:** Áp dụng cho **30 tham số cấu hình không bí mật** còn lại (Region, Cognito IDs, RDS host/port/db metadata, SQS URLs/ARNs, Bedrock ModelIds, công tắc kiểm chứng AI, hạn ngạch AI, giới hạn tần suất và tên Log Group/Namespace của CloudWatch).

#### Bước 1: Tạo tham số cấu hình mẫu `/exammaker/dev/Bedrock/ModelId`

1. Mở **AWS Systems Manager → Application Management → Parameter Store → Create parameter** (hoặc chạy script tự động [`./infra/ssm/setup-ssm.sh`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/ssm/setup-ssm.sh)).
2. Cấu hình tham số `/exammaker/dev/Bedrock/ModelId` (ánh xạ tự động thành khóa `Bedrock:ModelId` trong .NET 10 `IConfiguration`):
  * *Name:* `/exammaker/dev/Bedrock/ModelId`
  * *Description:* `Active Bedrock inference profile ID (Claude Haiku 4.5 for dev, Claude Sonnet 4.6 for demo)`
  * *Tier:* `Standard` (tối đa 10.000 parameters, kích thước ≤ 4 KB, chi phí **\$0**)

![Tạo tham số /exammaker/dev/Bedrock/ModelId ở Tier Standard]({{< relurl "images/workshop-evidence/5.8-ssm-parameter-store/01-create-parameter-exammaker-dev-bedrock-modelid-on-standard-tier.png" >}})

#### Bước 2: Chọn Type & Giá trị cho `/exammaker/dev/Bedrock/ModelId`

* *Type:* `String` (vì `ModelId` là định danh inference profile không phải mật khẩu; riêng khi tạo `/exammaker/dev/ConnectionStrings/ExamMaker`, chọn **`SecureString`** với KMS key `alias/aws/ssm`).
* *Data type:* `text`
* *Value:* `global.anthropic.claude-haiku-4-5-20251001-v1:0` (chuyển sang `global.anthropic.claude-sonnet-4-6` khi demo mà không cần sửa mã nguồn).
* Bấm **Create parameter**.

![Cấu hình Type String và giá trị Bedrock ModelId]({{< relurl "images/workshop-evidence/5.8-ssm-parameter-store/02-configure-string-type-and-bedrock-modelid-value.png" >}})

---

### 2. Bản đồ Toàn bộ 33 Tham số Phân tách 2 Nhánh Bảo mật (`31` + `2`)

Hệ thống chuẩn hóa đúng **33 tham số** chia thành **2 nhánh phân quyền độc lập**:
- **31 tham số ứng dụng** dưới nhánh **`/exammaker/dev/*`** (gồm `30` tham số `String` và `1` tham số `SecureString` là `ConnectionStrings/ExamMaker`) — cấp quyền đọc (`ssm:GetParametersByPath`) cho `aem-exammaker-ec2-role`.
- **2 tham số bí mật vận hành (`SecureString`)** cô lập riêng dưới nhánh **`/exammaker-ops/dev/*`** để role runtime của máy chủ EC2 hoàn toàn không thể đọc trực tiếp nhánh `/exammaker-ops/dev/*`.

| Nhóm cấu hình | Đường dẫn Tham số SSM (`33` tham số) | Số lượng | Kiểu (`Type`) | Giá trị chuẩn / Mô tả |
| :--- | :--- | :---: | :---: | :--- |
| **AWS Core** | `/exammaker/dev/AWS/Region` | `1` | `String` | `ap-southeast-1` |
| **Cognito (`5.7`)** | `/exammaker/dev/Cognito/{Region,UserPoolId,ClientId,HostedUiDomain,Authority}` | `5` | `String` | Thông tin định danh User Pool `ap-southeast-1_<POOL_ID>` & SPA Client |
| **RDS Connection (`5.5`)** | `/exammaker/dev/ConnectionStrings/ExamMaker` | `1` | **`SecureString`** | Chuỗi kết nối Npgsql (`SSL Mode=Require`, mã hóa KMS `alias/aws/ssm`) |
| **RDS Metadata (`5.5`)** | `/exammaker/dev/Rds/{InstanceId,Endpoint,Port,Database,Username}` | `5` | `String` | `exammaker-dev-pg`, cổng `5432`, DB `exammaker`, user `exammaker_admin` |
| **SQS & DLQ (`5.6`)** | `/exammaker/dev/Sqs/{AiJobsQueueUrl,AiJobsQueueArn,AiJobsDlqUrl,AiJobsDlqArn}` | `4` | `String` | URL và ARN của `exammaker-dev-ai-jobs` và `exammaker-dev-ai-jobs-dlq` |
| **Bedrock (`5.4`)** | `/exammaker/dev/Bedrock/{Region,ModelId,DevModelId,DemoModelId}` | `4` | `String` | `ap-southeast-1`, profile `claude-haiku-4-5` (dev) & `claude-sonnet-4-6` (demo) |
| **AI Generation** | `/exammaker/dev/AiGeneration/VerifyAnswers` | `1` | `String` | `false` khi dev (tiết kiệm token), đổi sang `true` khi demo |
| **AI Quota** | `/exammaker/dev/AiQuota/{JobsPerUserPerDay,MaxQuestionsPerJob,TokensPerUserPerDay,SystemTokensPerDay,MaxNoteLength,MaxAttempts}` | `6` | `String` | `10` lượt/ngày, `10` câu/lượt, `100000` token/user/ngày, `500000` token/hệ thống/ngày, note `1000` ký tự, `MaxAttempts = 3` |
| **AI Rate Limit** | `/exammaker/dev/AiRateLimit/{PermitLimit,Window}` | `2` | `String` | `5` requests / `00:01:00` (1 phút) |
| **CloudWatch (`5.11`)** | `/exammaker/dev/CloudWatch/{LogGroupName,MetricNamespace}` | `2` | `String` | `/exammaker/dev/app` và `ExamMaker/Dev` |
| **Ops Secrets (Cô lập)** | `/exammaker-ops/dev/Rds/MasterPassword`<br>`/exammaker-ops/dev/Origin/VerifySecret` | `2` | **`SecureString`** | Lưu mật khẩu gốc DB và secret nội bộ OPS ngoài phạm vi đọc của EC2 role |

![Xác nhận danh sách tham số trên SSM Parameter Store]({{< relurl "images/workshop-evidence/5.8-ssm-parameter-store/03-verify-parameters-in-ssm-parameter-store.png" >}})

---

### 3. Kiểm chứng 19 Tiêu chí bằng AWS CLI

```bash
# Chạy script dựng và đồng bộ tự động cây tham số SSM (create-if-absent an toàn)
./infra/ssm/setup-ssm.sh

# Chạy script nghiệm thu tự động kiểm tra đủ 19 tiêu chí bảo mật, kiểu SecureString & Tier Standard ($0)
./infra/ssm/verify-ssm.sh

# Đếm số tham số dưới nhánh ứng dụng /exammaker/dev/ (chuẩn: 31 tham số)
aws ssm get-parameters-by-path \
  --path "/exammaker/dev" \
  --recursive \
  --region ap-southeast-1 \
  --query 'length(Parameters)'

# Đếm số tham số bí mật vận hành dưới /exammaker-ops/dev/ (chuẩn: 2 tham số SecureString)
aws ssm get-parameters-by-path \
  --path "/exammaker-ops/dev" \
  --recursive \
  --region ap-southeast-1 \
  --query 'length(Parameters)'
```

{{% notice tip %}}
**Bảo mật Quyền tối thiểu (Least Privilege) & Chi phí \$0/tháng:**
- Tách riêng nhánh `/exammaker-ops/dev/*` giúp `aem-exammaker-ec2-role` chỉ được phép gọi `GetParametersByPath` trên `/exammaker/dev/*`.
- Toàn bộ **33 tham số** (`31` dưới `/exammaker/dev/*` + `2` dưới `/exammaker-ops/dev/*`) đều ở phân tầng **Standard** và mã hóa `SecureString` bằng khóa AWS-managed `alias/aws/ssm`, giữ chi phí quản trị cấu hình ở mức **\$0/tháng**.
{{% /notice %}}

**Mốc đối chiếu:** danh sách chuẩn tại revision này gồm **33 tham số: 31 application + 2 ops**, với **30 String và 3 SecureString** tính trên cả hai prefix. `Bedrock/ModelId` là String; connection string chứa mật khẩu và hai ops secret là SecureString. `Origin/VerifySecret` là key còn giữ để tương thích script cũ, không có nghĩa CloudFront đang hoạt động. Khi đổi SSM, restart tiến trình API/worker cần nạp lại cấu hình; không giả định tự reload. Số lượng key trong ảnh là bằng chứng tại thời điểm chụp, không thay thế kiểm tra tên/kiểu/giá trị.

### Khóa KMS và tham số origin cũ

Với AWS managed key `alias/aws/ssm`, chính sách mặc định của key cấp khả năng Decrypt cho principal trong cùng tài khoản; quyền đọc vẫn bị giới hạn bởi SSM/IAM và explicit deny. Vì vậy template runtime không cần thêm một statement `kms:Decrypt` riêng chỉ cho key mặc định này. Nếu chuyển sang customer managed key, phải cấp `kms:Decrypt` trên đúng ARN key và kiểm tra key policy; không dùng wildcard cho mọi key. Xem [tài liệu AWS về quyền Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-setting-up.html).

Ở revision `27c2ce7`, script setup/verify vẫn tạo hoặc kiểm tra `Origin/VerifySecret`; Workshop tiếp tục ghi nhận 33 tham số để khớp code, không âm thầm đổi thành 32. Để loại bỏ key: cập nhật cả setup, verify, runbook và inventory trong repository ứng dụng; chạy kiểm tra lại để không còn phụ thuộc; sau đó người vận hành mới xóa key trên AWS. Khi hoàn tất thay đổi đó, inventory sẽ là 31 application + 1 ops (32 tổng, 30 String + 2 SecureString). Việc xóa secret và sửa repository ứng dụng chưa được thực hiện trong lần chỉnh website này.


**Theo dõi gỡ secret cũ:** người giữ tài khoản AWS chịu trách nhiệm. Hạn xử lý: trước buổi nghiệm thu cuối, sau khi cập nhật và kiểm tra setup/verify trong repository ứng dụng. Ngày xóa thực tế: chưa xác nhận. Chưa đổi inventory thành 32 khi script vẫn kiểm tra key này; không coi ghi chú này là bằng chứng đã xóa.
