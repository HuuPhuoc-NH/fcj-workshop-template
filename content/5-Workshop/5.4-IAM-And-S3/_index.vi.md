---
title : "Thiết lập IAM Roles, GitHub OIDC & S3 Artifact Buckets"
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
aliases:
  - "/vi/5-workshop/5.4-section/"
  - "/vi/5-workshop/5.4-iam-and-s3-cd/"
---

Trong phần này, chúng ta thiết lập nền tảng định danh bảo mật và kho lưu trữ gói cài đặt (Artifact Storage) trước khi khởi tạo máy chủ và ứng dụng: gồm **GitHub OIDC Identity Provider** (`token.actions.githubusercontent.com`), **3 IAM Roles** (`aem-*`) theo chuẩn **Least Privilege** (không dùng Access Key dài hạn trên máy chủ EC2 và pipeline CI/CD, không mở SSH port 22), **2 S3 Buckets riêng tư** (`aem-dev-backend-artifacts-<unique-suffix>` & `aem-dev-frontend-artifacts-<unique-suffix>`), đồng thời kiểm chứng quyền gọi 2 inference profiles của **Amazon Bedrock**.

{{% notice info %}}
**Tại sao phải thiết lập IAM Roles & S3 Buckets ở mục `5.4`?**
Máy chủ **EC2 (`5.9`)** cần gắn Instance Profile **`aem-exammaker-ec2-role`** ngay khi khởi tạo để kết nối với **SSM Fleet Manager**, đọc cấu hình từ **SSM Parameter Store (`5.8`)**, đẩy log/metric lên **CloudWatch (`5.11`)**, gọi **SQS (`5.6`) / Bedrock** và tải gói release từ **2 S3 Buckets** này. Đồng thời, tên bucket cũng cần có sẵn để khai báo vào SSM Parameter Store và pipeline CI/CD (`5.10`).
{{% /notice %}}

---

### 1. Thiết lập GitHub OIDC Identity Provider (Zero Static Access Keys cho CI/CD)

Để loại bỏ hoàn toàn việc lưu AWS Access Key / Secret Key dài hạn trên GitHub Actions (trong khi thao tác dựng hạ tầng ban đầu của người vận hành thực hiện qua AWS CloudShell hoặc phiên CLI quản trị ngắn hạn), chúng ta cấu hình liên kết danh tính **OpenID Connect (OIDC)** giữa GitHub Actions và AWS IAM:

1. Mở **AWS IAM → Access management → Identity providers → Add provider**.
2. Cấu hình thông số OIDC chuẩn của GitHub Actions:
   * *Provider type:* `OpenID Connect`
   * *Provider URL:* `https://token.actions.githubusercontent.com`
   * *Audience:* `sts.amazonaws.com`
3. Bấm **Add provider** và xác nhận provider `token.actions.githubusercontent.com` đã xuất hiện trong danh sách:

![Xác nhận GitHub OIDC Identity Provider trên AWS IAM]({{< relurl "images/workshop-evidence/5.4-iam-and-s3/01-verify-github-oidc-identity-provider-in-aws-iam.png" >}})

*Hình 5.4-1. IAM Identity Providers hiển thị `token.actions.githubusercontent.com`.*

---

### 2. Thiết lập 3 IAM Roles (`aem-*`) theo Nguyên tắc Least Privilege

Mở **AWS IAM → Roles** và lọc theo tiền tố `aem-` để khởi tạo và kiểm tra đầy đủ **3 IAM Roles** chuyên biệt của dự án:

1. **`aem-exammaker-ec2-role`** *(Trusted entity: `AWS Service: ec2.amazonaws.com`)*:
   - Gắn AWS managed policy **`AmazonSSMManagedInstanceCore`** để vận hành máy chủ qua **SSM Session Manager & Run Command** mà không cần mở cổng 22 SSH.
   - Gắn inline policy theo đúng mẫu [`infra/iam/exammaker-ec2-policy.example.json`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/iam/exammaker-ec2-policy.example.json):
     - **SQS (`SqsJobQueue`):** chỉ cho phép `sqs:SendMessage`, `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:ChangeMessageVisibility`, `sqs:GetQueueAttributes` trên ARN hàng đợi chính `exammaker-dev-ai-jobs` (không cấp quyền xóa/purge queue và không cấp quyền đọc DLQ).
     - **Amazon Bedrock (`BedrockInferenceProfileInvocation` & `BedrockFoundationModelViaApprovedProfile`):** chỉ cấp `bedrock:InvokeModel` trên đúng **2 ARN inference profile đã duyệt** (`Claude Haiku 4.5` cho dev và `Claude Sonnet 4.6` cho demo), đồng thời statement cho phép gọi foundation model bắt buộc gắn điều kiện **`ArnEquals` trên `bedrock:InferenceProfileArn`** để chặn tuyệt đối việc gọi trực tiếp hoặc gọi sang các model Claude đắt tiền khác ngoài 2 profile đã chốt (đặc tả dự án mục 14).
     - **Amazon Cognito (`CognitoAdminForConfiguredPool`):** liệt kê rõ các thao tác quản trị user/group cần thiết cùng `ListGroups` và `ListUsers`, giới hạn theo ARN user pool. Không cấp wildcard `cognito-idp:Admin*`.
     - **SSM Parameter Store (`ReadConfiguredParameters`):** chỉ đọc (`ssm:GetParameter`, `ssm:GetParameters`, `ssm:GetParametersByPath`) dưới nhánh ứng dụng `/exammaker/dev` và `/exammaker/dev/*` (tuyệt đối không cấp quyền trên nhánh `/exammaker-ops/dev/*`).
     - **CloudWatch Logs & Metrics (`WriteApplicationLogs` & `PublishApplicationMetrics`):** cấp quyền `logs:CreateLogStream`, `logs:DescribeLogStreams`, `logs:PutLogEvents` trên Log Group `/exammaker/dev/app` và `cloudwatch:PutMetricData` gắn điều kiện `StringEquals` khóa chặt `cloudwatch:namespace == "ExamMaker/Dev"`.
     - **S3 Artifact Read (`ReadBackendReleaseArtifacts`):** chỉ đọc (`s3:GetObject`) trên gói release để tải về giải nén khi deploy.
2. **`aem-github-backend-deploy-role`** *(Trusted entity: `Web identity: token.actions.githubusercontent.com`)*:
   - Khóa chặt điều kiện Trust Policy bằng **`StringEquals`** vào repository của dự án (theo định dạng **immutable subject**), nhánh `refs/heads/main` và đúng claim `"token.actions.githubusercontent.com:workflow": "Deploy backend"`.
3. **`aem-github-frontend-deploy-role`** *(Trusted entity: `Web identity: token.actions.githubusercontent.com`)*:
   - Khóa chặt điều kiện Trust Policy bằng **`StringEquals`** vào repository của dự án (theo định dạng **immutable subject**), nhánh `refs/heads/main` và đúng claim `"token.actions.githubusercontent.com:workflow": "Deploy frontend"`.

#### A. Mẫu Trust Policy JSON cho GitHub OIDC (Định dạng Immutable Subject & Khóa Workflow Claim)

{{% notice warning %}}
**Lưu ý quan trọng về định dạng `sub` (Immutable Subject trên GitHub OIDC):**
Repository sử dụng định dạng **immutable subject** của GitHub OIDC — claim `sub` chứa cả ID số bất biến của owner và repository (`repo:<owner>@<owner_id>/<repo>@<repo_id>:ref:refs/heads/main`), không chỉ chứa tên chữ như wizard mặc định của IAM Console (`repo:<owner>/<repo>:ref:refs/heads/main`). Nếu giữ nguyên JSON do wizard IAM sinh ra, GitHub Actions sẽ bị từ chối với lỗi `Not authorized to perform sts:AssumeRoleWithWebIdentity`.
{{% /notice %}}

Trước khi gắn Trust Policy, kiểm tra prefix `sub` thực tế của repository bằng GitHub CLI:

```bash
gh api repos/<owner>/<repo>/actions/oidc/customization/sub --jq .sub_claim_prefix
# Ví dụ kết quả: repo:<owner>@<owner_id>/<repo>@<repo_id>
```

Dưới đây là mẫu Trust Policy chuẩn ([`infra/iam/github-actions-oidc-trust-policy.example.json`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/iam/github-actions-oidc-trust-policy.example.json) và [`github-actions-backend-oidc-trust-policy.example.json`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/iam/github-actions-backend-oidc-trust-policy.example.json)) sử dụng **`StringEquals`** cho cả 4 claims (`aud`, `sub`, `workflow`, `ref`). Với `aem-github-backend-deploy-role`, chỉ cần đổi giá trị `"token.actions.githubusercontent.com:workflow"` thành `"Deploy backend"`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GitHubActionsMainOnly",
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::${AWS_ACCOUNT_ID}:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:<GITHUB_ORG>@<OWNER_ID>/<GITHUB_REPO>@<REPO_ID>:ref:refs/heads/main",
          "token.actions.githubusercontent.com:workflow": "Deploy frontend",
          "token.actions.githubusercontent.com:ref": "refs/heads/main"
        }
      }
    }
  ]
}
```

#### B. Mẫu Inline Permissions Policy cho `aem-exammaker-ec2-role` (Khóa chặt `bedrock:InferenceProfileArn`)

Mẫu [`infra/iam/exammaker-ec2-policy.example.json`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/iam/exammaker-ec2-policy.example.json) tách riêng quyền gọi inference profile và quyền gọi foundation model đích kèm điều kiện `ArnEquals` trên `bedrock:InferenceProfileArn`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SqsJobQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:ChangeMessageVisibility",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes",
        "sqs:ReceiveMessage",
        "sqs:SendMessage"
      ],
      "Resource": "${SQS_QUEUE_ARN}"
    },
    {
      "Sid": "BedrockInferenceProfileInvocation",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel"
      ],
      "Resource": [
        "${BEDROCK_HAIKU_INFERENCE_PROFILE_ARN}",
        "${BEDROCK_SONNET_INFERENCE_PROFILE_ARN}"
      ]
    },
    {
      "Sid": "BedrockFoundationModelViaApprovedProfile",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel"
      ],
      "Resource": [
        "arn:aws:bedrock:*::foundation-model/${BEDROCK_HAIKU_FOUNDATION_MODEL_ID}",
        "arn:aws:bedrock:*::foundation-model/${BEDROCK_SONNET_FOUNDATION_MODEL_ID}",
        "arn:aws:bedrock:::foundation-model/${BEDROCK_HAIKU_FOUNDATION_MODEL_ID}",
        "arn:aws:bedrock:::foundation-model/${BEDROCK_SONNET_FOUNDATION_MODEL_ID}"
      ],
      "Condition": {
        "ArnEquals": {
          "bedrock:InferenceProfileArn": [
            "${BEDROCK_HAIKU_INFERENCE_PROFILE_ARN}",
            "${BEDROCK_SONNET_INFERENCE_PROFILE_ARN}"
          ]
        }
      }
    },
    {
      "Sid": "CognitoAdminForConfiguredPool",
      "Effect": "Allow",
      "Action": [
        "cognito-idp:AdminAddUserToGroup",
        "cognito-idp:AdminCreateUser",
        "cognito-idp:AdminDeleteUser",
        "cognito-idp:AdminDisableUser",
        "cognito-idp:AdminEnableUser",
        "cognito-idp:AdminGetUser",
        "cognito-idp:AdminListGroupsForUser",
        "cognito-idp:AdminRemoveUserFromGroup",
        "cognito-idp:AdminUpdateUserAttributes",
        "cognito-idp:AdminUserGlobalSignOut",
        "cognito-idp:ListGroups",
        "cognito-idp:ListUsers"
      ],
      "Resource": "${COGNITO_USER_POOL_ARN}"
    },
    {
      "Sid": "ReadConfiguredParameters",
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters",
        "ssm:GetParametersByPath"
      ],
      "Resource": [
        "${PARAMETER_ARN_PREFIX}",
        "${PARAMETER_ARN_PREFIX}/*"
      ]
    },
    {
      "Sid": "WriteApplicationLogs",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:DescribeLogStreams",
        "logs:PutLogEvents"
      ],
      "Resource": [
        "${CLOUDWATCH_LOG_GROUP_ARN}",
        "${CLOUDWATCH_LOG_GROUP_ARN}:*"
      ]
    },
    {
      "Sid": "PublishApplicationMetrics",
      "Effect": "Allow",
      "Action": "cloudwatch:PutMetricData",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "cloudwatch:namespace": "${CLOUDWATCH_METRIC_NAMESPACE}"
        }
      }
    },
    {
      "Sid": "ReadBackendReleaseArtifacts",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "${BACKEND_ARTIFACTS_OBJECT_ARN}"
    },
    {
      "Sid": "ReadFrontendReleaseArtifacts",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "${FRONTEND_ARTIFACTS_BUCKET_ARN}/frontend/releases/*"
    }
  ]
}
```

#### C. Mẫu Inline Permissions Policy cho GitHub OIDC Deploy Roles

Policy của `aem-github-backend-deploy-role` ([`infra/iam/github-actions-backend-deploy-policy.example.json`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/iam/github-actions-backend-deploy-policy.example.json)) giới hạn quyền S3 vào đúng tiền tố `backend/releases/*` và chỉ cho phép gửi lệnh SSM tới máy chủ EC2 có tag `Name=aem-exammaker-ec2`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UploadBackendReleaseArtifacts",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject"
      ],
      "Resource": "${BACKEND_ARTIFACTS_BUCKET_ARN}/backend/releases/*"
    },
    {
      "Sid": "ListBackendReleaseBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "${BACKEND_ARTIFACTS_BUCKET_ARN}",
      "Condition": {
        "StringLike": {
          "s3:prefix": "backend/releases/*"
        }
      }
    },
    {
      "Sid": "ResolveTaggedEc2Instance",
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    },
    {
      "Sid": "SendSsmRunShellScriptToEc2",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ssm:ap-southeast-1::document/AWS-RunShellScript"
      ]
    },
    {
      "Sid": "SendSsmCommandToAppInstanceOnly",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": "arn:aws:ec2:ap-southeast-1:${AWS_ACCOUNT_ID}:instance/*",
      "Condition": {
        "StringEquals": {
          "ssm:resourceTag/Name": "aem-exammaker-ec2"
        }
      }
    },
    {
      "Sid": "PollSsmCommandInvocation",
      "Effect": "Allow",
      "Action": [
        "ssm:GetCommandInvocation",
        "ssm:ListCommandInvocations"
      ],
      "Resource": "*"
    },
    {
      "Sid": "OptionalPreMigrationRdsSnapshot",
      "Effect": "Allow",
      "Action": [
        "rds:CreateDBSnapshot",
        "rds:DescribeDBSnapshots",
        "rds:DescribeDBInstances"
      ],
      "Resource": [
        "${RDS_INSTANCE_ARN}",
        "arn:aws:rds:ap-southeast-1:${AWS_ACCOUNT_ID}:snapshot:exammaker-dev-pre-mig-*"
      ]
    }
  ]
}
```

#### D. Policy riêng cho role deploy frontend

Gắn policy sau cho `aem-github-frontend-deploy-role`. Thay `${FRONTEND_ARTIFACTS_BUCKET_ARN}`, `${AWS_REGION}` và `${EC2_INSTANCE_ARN}` bằng tài nguyên thực tế. Role này chỉ upload vào `frontend/releases/*`, gửi lệnh tới đúng EC2 với document được nêu và đọc kết quả command. EC2 tải release bằng instance role có `s3:GetObject`; hai role có nhiệm vụ khác nhau.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageFrontendObjects",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "${FRONTEND_ARTIFACTS_BUCKET_ARN}/frontend/releases/*"
    },
    {
      "Sid": "SendFrontendDeployCommand",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ssm:${AWS_REGION}::document/AWS-RunShellScript",
        "${EC2_INSTANCE_ARN}"
      ]
    },
    {
      "Sid": "ReadFrontendDeployCommandResult",
      "Effect": "Allow",
      "Action": "ssm:GetCommandInvocation",
      "Resource": "*"
    }
  ]
}
```

![Kiểm tra danh sách 3 IAM Roles aem-* trên AWS IAM]({{< relurl "images/workshop-evidence/5.4-iam-and-s3/02-verify-all-3-aem-iam-roles-in-aws-iam.png" >}})

*Hình 5.4-2. Danh sách 3 IAM Roles tiền tố `aem-` gồm 1 EC2 runtime role và 2 GitHub OIDC deploy roles.*

![Chi tiết 3 IAM Roles aem-* với Trusted entities tương ứng]({{< relurl "images/workshop-evidence/5.4-iam-and-s3/03-detailed-view-of-the-3-aem-iam-roles-and-their-trusted-entities.png" >}})

*Hình 5.4-3. Đối chiếu Trusted entities (`AWS Service: ec2` và `OIDC token.actions.githubusercontent.com`).*

---

### 3. Khởi tạo 2 S3 Artifact Buckets Riêng tư (Backend & Frontend)

Hệ thống sử dụng 2 S3 Buckets riêng tư tại region **`ap-southeast-1`** để lưu trữ tập trung các gói phát hành có đánh phiên bản (hỗ trợ triển khai lặp lại và rollback tức thì). Vì tên S3 bucket là duy nhất trên toàn cầu, hãy thay `<unique-suffix>` bằng chuỗi hậu tố định danh riêng:
* **`aem-dev-backend-artifacts-<unique-suffix>`**: Lưu trữ gói release của `.NET 10 API`, `.NET 10 Worker` và `EF Core migration bundle` dưới nhánh `backend/releases/*`.
* **`aem-dev-frontend-artifacts-<unique-suffix>`**: Lưu trữ gói đóng gói bản build tĩnh của `Next.js` (`out/`) dưới nhánh `frontend/releases/*`.

#### Bước 1: Tạo S3 Bucket tại `ap-southeast-1`

1. Mở **Amazon S3 → Create bucket**.
2. Cấu hình thông tin định danh cho từng bucket:
   * *AWS Region:* `Asia Pacific (Singapore) ap-southeast-1`
   * *Bucket type:* `General purpose` · **Namespace:** `Global namespace`
   * *Bucket name:* `aem-dev-backend-artifacts-<unique-suffix>` (và tương tự cho `aem-dev-frontend-artifacts-<unique-suffix>`).

![Khởi tạo S3 Artifact Bucket cho Backend tại ap-southeast-1]({{< relurl "images/workshop-evidence/5.4-iam-and-s3/04-create-s3-artifact-bucket-for-backend-in-ap-southeast-1.png" >}})

*Hình 5.4-4. Khởi tạo S3 Artifact Bucket tại region `ap-southeast-1`.*

#### Bước 2: Bật Block All Public Access, SSE-S3 & Lifecycle 30 Ngày

* *Object Ownership:* `ACLs disabled (recommended)` (`Bucket owner enforced`).
* *Block Public Access:* Bật **`Block all public access = Enabled`** 100% (chỉ cho phép truy cập thông qua IAM Roles của dự án).
* *Default encryption:* `Server-side encryption with Amazon S3 managed keys (SSE-S3)` (**\$0**).
* *Lifecycle rule:* Tự động xóa các gói artifact bản build cũ sau **`30 days`** để tránh tích lũy dung lượng lưu trữ vượt hạn mức dự toán.

![Cấu hình ACLs disabled, Block all public access và mã hóa SSE-S3]({{< relurl "images/workshop-evidence/5.4-iam-and-s3/05-configure-acls-disabled-block-all-public-access-and-sse-s3.png" >}})

*Hình 5.4-5. Bảo mật S3 Bucket với Block all public access và mã hóa mặc định SSE-S3.*

#### Bước 3: Kiểm tra danh sách 2 S3 Artifact Buckets của dự án

Trong giao diện **Amazon S3 → General purpose buckets**, xác nhận cả 2 bucket lưu trữ gói phát hành Backend và Frontend đã sẵn sàng tại `ap-southeast-1`:

![Danh sách S3 Buckets của dự án gồm kho lưu trữ Frontend và Backend artifacts]({{< relurl "images/workshop-evidence/5.4-iam-and-s3/06-project-s3-buckets-showing-frontend-and-backend-artifact-stores.png" >}})

*Hình 5.4-6. Danh sách S3 Buckets hiển thị kho lưu trữ gói cài đặt Frontend và Backend tại `ap-southeast-1`.*

---

### 4. Kích hoạt & Gọi thử Amazon Bedrock Inference Profiles (`ap-southeast-1`)

Do các model Claude 3 / 3.5 in-region cũ đã EOL tại `ap-southeast-1`, hệ thống sử dụng 2 cross-region inference profiles đang ở trạng thái **`ACTIVE`** trên **Amazon Bedrock**:
- **Dev / Test model:** `global.anthropic.claude-haiku-4-5-20251001-v1:0` (Claude Haiku 4.5 — \$1.00/1M input tokens, \$5.00/1M output tokens, ~\$0.024/job).
- **Demo model:** `global.anthropic.claude-sonnet-4-6` (Claude Sonnet 4.6 — \$3.00/1M input tokens, \$15.00/1M output tokens, ~\$0.072/job).

1. Mở **Amazon Bedrock Console (`ap-southeast-1`) → Cross-region inference → Inference profiles**, xác nhận cả 2 profile `global.anthropic.claude-haiku-4-5-20251001-v1:0` và `global.anthropic.claude-sonnet-4-6` có trạng thái **`Active`** (đối với tài khoản gọi model Anthropic lần đầu trên Bedrock, mở mục **Model catalog** và gửi biểu mẫu đăng ký use-case một lần để kích hoạt).
2. Kiểm tra trạng thái `ACTIVE` và gọi thử **Bedrock Converse API** trực tiếp từ AWS CLI:

```bash
# 1. Xác nhận 2 inference profiles ở trạng thái ACTIVE tại ap-southeast-1
aws bedrock list-inference-profiles \
  --region ap-southeast-1 \
  --query "inferenceProfileSummaries[?contains(inferenceProfileId, 'claude-haiku-4-5') || contains(inferenceProfileId, 'claude-sonnet-4-6')].{ProfileId:inferenceProfileId,Status:status,Type:type}" \
  --output table

# 2. Gọi thử Converse API (khớp với BedrockConverseClient trong AI worker)
aws bedrock-runtime converse \
  --region ap-southeast-1 \
  --model-id global.anthropic.claude-haiku-4-5-20251001-v1:0 \
  --messages '[{"role":"user","content":[{"text":"Reply with the single word: READY"}]}]' \
  --inference-config '{"maxTokens":16,"temperature":0}' \
  --query '{Reply:output.message.content[0].text,StopReason:stopReason,InputTokens:usage.inputTokens,OutputTokens:usage.outputTokens}'
```

Kết quả phản hồi mẫu:

```json
{
  "Reply": "READY",
  "StopReason": "end_turn",
  "InputTokens": 15,
  "OutputTokens": 4
}
```

---

### 5. Kiểm chứng IAM & S3 bằng AWS CLI

```bash
# Chạy script nghiệm thu tự động cho IAM Roles & S3 Artifact Bucket (10 tiêu chí)
./infra/deploy/verify-backend-cd.sh

# Kiểm tra GitHub OIDC Identity Provider
aws iam list-open-id-connect-providers

# Kiểm tra 3 IAM Roles tiền tố aem-
aws iam list-roles --query 'Roles[?starts_with(RoleName, `aem-`)].RoleName'

# Kiểm tra 2 S3 Artifact Buckets của dự án
aws s3api list-buckets --query 'Buckets[?contains(Name, `aem`) || contains(Name, `exam-maker`)].Name'
```

{{% notice tip %}}
**Zero Long-Lived Credentials trên EC2 / CI & Khóa chặt Chi phí Bedrock:**
- Máy chủ EC2 và các workflows trên GitHub Actions hoàn toàn dùng **IAM Instance Profile / OIDC Token ngắn hạn**, không lưu bất kỳ AWS Access Key dài hạn nào trên máy chủ hay GitHub Secrets.
- Điều kiện `ArnEquals` trên `bedrock:InferenceProfileArn` đảm bảo tiến trình Worker trên EC2 chỉ có thể gọi đúng 2 inference profiles đã được phê duyệt trong dự toán ngân sách \$200.
{{% /notice %}}

**Bổ sung quyền runtime cho frontend:** thay `${FRONTEND_ARTIFACTS_BUCKET_ARN}` bằng ARN bucket frontend thực tế. EC2 cần `s3:GetObject` trên `frontend/releases/*` để tải cả archive, checksum và script; chỉ có quyền bucket backend sẽ làm frontend deploy lỗi `AccessDenied`. JSON trust policy phía trên dùng `StringEquals` và immutable `sub`; giữ đúng `workflow=Deploy frontend` hoặc `Deploy backend` cho từng role, không đổi thành wildcard `StringLike`. Điều kiện `bedrock:InferenceProfileArn` trong policy Bedrock phải được giữ nguyên.

[Policy nguồn của role frontend](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/iam/github-actions-frontend-deploy-policy.example.json).
