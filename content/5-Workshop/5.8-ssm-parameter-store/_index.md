---
title: "SSM Parameter Store Configuration"
date: 2026-11-29
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
aliases:
  - /5-workshop/5.6-ssm-parameter-store/
  - /vi/5-workshop/5.6-ssm-parameter-store/
---

In this section, we centralize all **33 application parameters and operational secrets** in AWS Systems Manager Parameter Store on the **Standard tier ($0/month)** — eliminating hardcoded secrets in source code and avoiding plaintext `.env` files on the EC2 instance.

---

## 1. Create Configuration Parameter

### Step 1: Create Hierarchical Parameters Under `/exammaker/dev/*`

1. Open **AWS Systems Manager** → **Parameter Store** → **Create parameter**.
2. Create the sample parameter `/exammaker/dev/Bedrock/ModelId` (automatically loaded into .NET 10 `IConfiguration` at startup):

   - **Name:** `/exammaker/dev/Bedrock/ModelId`
   - **Description:** `Active Bedrock inference profile ID (Amazon Nova Lite APAC)`
   - **Tier:** `Standard` (up to 10,000 parameters, ≤ 4 KB each, $0)

<img src="/fcj-workshop-template/images/5-Workshop/5.6-ssm-parameter-store/sample-11.png" alt="Create Bedrock ModelId parameter on Standard Tier">

### Step 2: Select Parameter Type (`String` / `SecureString`) & Value

- **Type:** `String` (for sensitive values such as DB credentials, use `SecureString` encrypted with the default KMS key `alias/aws/ssm` at $0 cost).
- **Data type:** `text`
- **Value:** `apac.amazon.nova-lite-v1:0` (the approved Amazon Nova Lite inference profile for development, demo, and Vietnamese question generation).

<img src="/fcj-workshop-template/images/5-Workshop/5.6-ssm-parameter-store/sample-11.2.png" alt="Configure String type and Amazon Nova Lite ModelId value">

Click **Create parameter**.

---

## 2. Verify All 33 Parameters

### Verify My parameters (33 Parameters Split Across 2 Namespaces)

Confirm all **33 parameters** are provisioned cleanly:

- **31 application parameters** under `/exammaker/dev/*` (RDS connection, Cognito, SQS, Bedrock, AI quotas, and rate limits).
- **2 operational secret parameters** (`SecureString`) isolated under `/exammaker-ops/dev/*` so the EC2 runtime role cannot read administrative DB credentials.

Key AI cost-guardrail parameters stored in SSM:

- **AI Quotas** (`AiQuota`):
  - `JobsPerUserPerDay = 10` · `MaxQuestionsPerJob = 10`
  - `TokensPerUserPerDay = 100000` · `SystemTokensPerDay = 500000`
  - `MaxNoteLength = 1000` · `MaxAttempts = 3`
- **Rate Limiting** (`AiRateLimit`):
  - `PermitLimit = 5` requests / `Window = 00:01:00` (1 minute)

<img src="/fcj-workshop-template/images/5-Workshop/5.6-ssm-parameter-store/sample-12.png" alt="Verify all 33 parameters in SSM Parameter Store">

---

## 3. Verification via AWS CLI

```bash
# Run the automated verification script for all 33 parameters
./infra/ssm/verify-ssm.sh

# Or count parameters under the application namespace /exammaker/dev/
aws ssm get-parameters-by-path \
  --path "/exammaker/dev" \
  --recursive \
  --region ap-southeast-1 \
  --query 'length(Parameters)'
```

> **Tip — Least Privilege Security Design**
>
> - Isolating the 2 administrative DB secrets under `/exammaker-ops/dev/*` ensures `aem-exammaker-ec2-role` can read only `/exammaker/dev/*`, preventing runtime exposure of administrative credentials.
> - Keeping all parameters on the **Standard tier** with the default KMS key `alias/aws/ssm` maintains $0/month configuration-management cost.

