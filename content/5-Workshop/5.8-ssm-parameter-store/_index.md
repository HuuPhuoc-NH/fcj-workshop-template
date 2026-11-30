---
title : "Centralized Configuration with SSM Parameter Store"
weight : 8
chapter : false
pre : " <b> 5.8. </b> "
aliases:
  - "/en/5-workshop/5.8-section/"
---

With **S3 Buckets (`5.4`)**, **RDS PostgreSQL 16 (`5.5`)**, **SQS & DLQ (`5.6`)**, and **Amazon Cognito (`5.7`)** provisioned, we now centralize all connection strings, queue URLs, pool/client IDs, and operational secrets in **AWS Systems Manager Parameter Store** on the **Standard tier (\$0/month)** per [`docs/runbooks/parameter-store.md`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/runbooks/parameter-store.md) — eliminating hardcoded secrets in source code and avoiding plaintext credentials in `.env` files on the EC2 instance.

{{% notice info %}}
**Why Section `5.8` Comes After `5.4 → 5.7` and Before `5.9 (EC2)`:**
Parameter Store holds the live **RDS endpoint & password (`5.5`)**, **SQS queue URLs/ARNs (`5.6`)**, **Cognito `UserPoolId` & `ClientId` (`5.7`)**, and **Bedrock configuration (`5.4`)**. When the **EC2 runtime (`5.9`)** starts the `.NET 10 API` and `.NET 10 Worker` services, they load their entire runtime configuration directly from `/exammaker/dev/*` into `IConfiguration`.
{{% /notice %}}

---

### 1. Create Standard Configuration Parameters & `String` vs `SecureString` Classification

#### Parameter Type (`String` vs `SecureString`) Classification Rule

- **`SecureString` (encrypted with the default AWS-managed KMS key `alias/aws/ssm` — \$0):** Mandatory for the **3 parameters containing passwords or secrets**: `/exammaker/dev/ConnectionStrings/ExamMaker` (PostgreSQL connection string containing password), `/exammaker-ops/dev/Rds/MasterPassword`, and `/exammaker-ops/dev/Origin/VerifySecret`.
- **`String`:** Used for the remaining **30 non-secret configuration parameters** (Region, Cognito IDs, RDS host/port/db metadata, SQS URLs/ARNs, Bedrock ModelIds, AI answer verification toggle, AI quotas, rate limits, and CloudWatch Log Group/Namespace names).

#### Step 1: Create Sample Parameter `/exammaker/dev/Bedrock/ModelId`

1. Open **AWS Systems Manager → Application Management → Parameter Store → Create parameter** (or run the automated script [`./infra/ssm/setup-ssm.sh`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/ssm/setup-ssm.sh)).
2. Create `/exammaker/dev/Bedrock/ModelId` (automatically mapped to `Bedrock:ModelId` in .NET 10 `IConfiguration` at startup):
  * *Name:* `/exammaker/dev/Bedrock/ModelId`
  * *Description:* `Active Bedrock inference profile ID (Claude Haiku 4.5 for dev, Claude Sonnet 4.6 for demo)`
  * *Tier:* `Standard` (up to 10,000 parameters, ≤ 4 KB each, **\$0**)

![Create parameter /exammaker/dev/Bedrock/ModelId on Standard Tier]({{< relurl "images/workshop-evidence/5.8-ssm-parameter-store/01-create-parameter-exammaker-dev-bedrock-modelid-on-standard-tier.png" >}})

#### Step 2: Select Parameter Type & Value for `/exammaker/dev/Bedrock/ModelId`

* *Type:* `String` (because `ModelId` is a non-secret inference profile identifier; when creating `/exammaker/dev/ConnectionStrings/ExamMaker`, select **`SecureString`** with KMS key `alias/aws/ssm`).
* *Data type:* `text`
* *Value:* `global.anthropic.claude-haiku-4-5-20251001-v1:0` (switch seamlessly to `global.anthropic.claude-sonnet-4-6` for live demos without code changes).
* Click **Create parameter**.

![Configure String type and Bedrock ModelId value]({{< relurl "images/workshop-evidence/5.8-ssm-parameter-store/02-configure-string-type-and-bedrock-modelid-value.png" >}})

---

### 2. Complete Map of All 33 Parameters Split Across 2 Security Namespaces (`31` + `2`)

The platform standardizes exactly **33 parameters** across **2 isolated security namespaces**:
- **31 application parameters** under **`/exammaker/dev/*`** (`30` `String` parameters and `1` `SecureString` parameter `ConnectionStrings/ExamMaker`) — readable via `ssm:GetParametersByPath` by `aem-exammaker-ec2-role`.
- **2 operational secret parameters (`SecureString`)** isolated under **`/exammaker-ops/dev/*`** outside the read scope of the EC2 runtime IAM role.

| Configuration Group | SSM Parameter Path (`33` parameters total) | Count | Type | Default / Target Value |
| :--- | :--- | :---: | :---: | :--- |
| **AWS Core** | `/exammaker/dev/AWS/Region` | `1` | `String` | `ap-southeast-1` |
| **Cognito (`5.7`)** | `/exammaker/dev/Cognito/{Region,UserPoolId,ClientId,HostedUiDomain,Authority}` | `5` | `String` | User Pool `ap-southeast-1_<POOL_ID>` & SPA Client identifiers |
| **RDS Connection (`5.5`)** | `/exammaker/dev/ConnectionStrings/ExamMaker` | `1` | **`SecureString`** | Npgsql connection string (`SSL Mode=Require`, KMS key `alias/aws/ssm`) |
| **RDS Metadata (`5.5`)** | `/exammaker/dev/Rds/{InstanceId,Endpoint,Port,Database,Username}` | `5` | `String` | `exammaker-dev-pg`, port `5432`, DB `exammaker`, user `exammaker_admin` |
| **SQS & DLQ (`5.6`)** | `/exammaker/dev/Sqs/{AiJobsQueueUrl,AiJobsQueueArn,AiJobsDlqUrl,AiJobsDlqArn}` | `4` | `String` | Queue URLs and ARNs for `exammaker-dev-ai-jobs` and `exammaker-dev-ai-jobs-dlq` |
| **Bedrock (`5.4`)** | `/exammaker/dev/Bedrock/{Region,ModelId,DevModelId,DemoModelId}` | `4` | `String` | `ap-southeast-1`, `claude-haiku-4-5` (dev) & `claude-sonnet-4-6` (demo) profiles |
| **AI Generation** | `/exammaker/dev/AiGeneration/VerifyAnswers` | `1` | `String` | `false` during dev (saves tokens), `true` during live demo |
| **AI Quota** | `/exammaker/dev/AiQuota/{JobsPerUserPerDay,MaxQuestionsPerJob,TokensPerUserPerDay,SystemTokensPerDay,MaxNoteLength,MaxAttempts}` | `6` | `String` | `10` jobs/day, `10` questions/job, `100000` user tokens/day, `500000` system tokens/day, `1000` char note limit, `MaxAttempts = 3` |
| **AI Rate Limit** | `/exammaker/dev/AiRateLimit/{PermitLimit,Window}` | `2` | `String` | `5` requests / `00:01:00` (1 minute) |
| **CloudWatch (`5.11`)** | `/exammaker/dev/CloudWatch/{LogGroupName,MetricNamespace}` | `2` | `String` | `/exammaker/dev/app` and `ExamMaker/Dev` |
| **Ops Secrets (Isolated)** | `/exammaker-ops/dev/Rds/MasterPassword`<br>`/exammaker-ops/dev/Origin/VerifySecret` | `2` | **`SecureString`** | Master DB password and ops secret isolated outside EC2 runtime role |

![Verify parameters in SSM Parameter Store]({{< relurl "images/workshop-evidence/5.8-ssm-parameter-store/03-verify-parameters-in-ssm-parameter-store.png" >}})

---

### 3. Automated 19-Check Verification via AWS CLI

```bash
# Run the idempotent setup script to populate SSM parameters (create-if-absent)
./infra/ssm/setup-ssm.sh

# Run the automated 19-check verification script (verifies SecureString, Standard tier, and active Bedrock profiles)
./infra/ssm/verify-ssm.sh

# Count parameters under the application namespace /exammaker/dev/ (expected: 31)
aws ssm get-parameters-by-path \
  --path "/exammaker/dev" \
  --recursive \
  --region ap-southeast-1 \
  --query 'length(Parameters)'

# Count operational secrets under /exammaker-ops/dev/ (expected: 2 SecureString parameters)
aws ssm get-parameters-by-path \
  --path "/exammaker-ops/dev" \
  --recursive \
  --region ap-southeast-1 \
  --query 'length(Parameters)'
```

{{% notice tip %}}
**Least-Privilege Security Design & \$0/Month Governance:**
- Isolating `/exammaker-ops/dev/*` ensures `aem-exammaker-ec2-role` can only invoke `GetParametersByPath` on `/exammaker/dev/*`.
- Keeping all **33 parameters** (`31` under `/exammaker/dev/*` + `2` under `/exammaker-ops/dev/*`) on the **Standard tier** with default KMS key `alias/aws/ssm` maintains **\$0/month** configuration management cost.
{{% /notice %}}

**Reference inventory:** this revision documents **33 parameters: 31 application + 2 ops**, totaling **30 String and 3 SecureString** across both prefixes. `Bedrock/ModelId` is String; the password-bearing connection string and two ops secrets are SecureString. `Origin/VerifySecret` remains for legacy script compatibility, not an active CloudFront dependency. Restart affected API/worker processes after SSM changes to reload settings; do not assume automatic reload. A screenshot count does not replace checking names, types and values.

### KMS key and legacy origin parameter

For AWS managed key `alias/aws/ssm`, the default key policy grants Decrypt capability to principals in the same account; parameter reads remain subject to SSM/IAM permissions and explicit denies. The runtime example therefore does not need a separate `kms:Decrypt` statement just for this default key. If migrating to a customer managed key, grant `kms:Decrypt` on that exact key ARN and verify its key policy; do not grant all-key access. See [AWS Parameter Store permission documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-setting-up.html).

At revision `27c2ce7`, setup/verification scripts still create or check `Origin/VerifySecret`; this Workshop keeps the 33-parameter inventory aligned with code instead of silently claiming 32. To retire the key: update setup, verification, runbook and inventory in the application repository; rerun checks to establish no remaining dependency; only then should an operator delete the AWS parameter. The resulting inventory would be 31 application + 1 ops (32 total, 30 String + 2 SecureString). Secret deletion and application-repository changes were not performed in this website edit.


**Legacy secret retirement tracking:** the AWS account operator owns this task. Completion deadline: before final acceptance, after updating and testing setup/verification in the application repository. Actual deletion date: unconfirmed. Do not claim a 32-parameter inventory while scripts still require this key; this note is not deletion evidence.
