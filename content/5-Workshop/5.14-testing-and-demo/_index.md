---
title: "Testing, Validation & Demo"
date: 2026-11-29
weight: 14
chapter: false
pre: " <b> 5.14. </b> "
aliases:
  - /5-workshop/5.10-testing-and-demo/
  - /vi/5-workshop/5.10-testing-and-demo/
---

This section documents the automated CLI validation suite across all provisioned AWS services (`5.3` through `5.9`), end-to-end functional and failure testing via **CloudWatch Logs / Metrics / Alarms**, key **Troubleshooting** lessons, and **Live Demo** verification.

---

## 1. Automated Infrastructure Verification via CLI

Run the 7 automated verification scripts from the repository root or AWS CloudShell to verify that **Cognito, RDS, SQS, SSM, CloudWatch, Budgets, and IAM/S3 CD** all report **`PASSED`**:

```bash
./infra/cognito/verify-cognito.sh && \
./infra/rds/verify-rds.sh && \
./infra/sqs/verify-sqs.sh && \
./infra/ssm/verify-ssm.sh && \
./infra/cloudwatch/verify-cloudwatch.sh && \
./infra/budgets/verify-budgets.sh && \
./infra/deploy/verify-backend-cd.sh
```

## 2. End-to-End Functional Testing & Observability Validation

### A. Authentication & RBAC Enforcement (Cognito → API)

1. Open `https://app.khaothiai.xyz/` and sign in with a `teacher` account through Cognito Managed Login (PKCE).
2. Validate API health and unauthorized request rejection:

```bash
# Check Backend API health endpoint
curl -i https://app.khaothiai.xyz/api/health

# Verify unauthenticated request is rejected (expected HTTP 401 Unauthorized)
curl -i https://app.khaothiai.xyz/api/exams
```

### B. Asynchronous AI Generation & Failure Scenarios

1. **Happy Path:** A teacher submits a request to generate 5 multiple-choice questions → the API responds immediately with `202 Accepted` → the job enters **`exammaker-dev-ai-jobs`** → the background Worker polls via Long Polling (`20s`), invokes **Amazon Bedrock**, and persists generated items to **`exammaker-dev-pg`** (`exammaker`).
2. **Error & Quota Scenarios:**
   - Exceeding **5 requests/minute** (`AiRateLimit`) returns **`429 Too Many Requests`** to protect Bedrock quotas.
   - If a job fails **3 consecutive times**, the SQS Redrive Policy isolates the message in **`exammaker-dev-ai-jobs-dlq`**, and CloudWatch Alarm **`exammaker-dev-sqs-dlq-depth`** sends an email alert through SNS Topic **`exammaker-dev-alerts`**.
3. **CloudWatch Logs & Metrics Verification:**
   - Inspect **CloudWatch → Log groups → `/exammaker/dev/app`** to confirm structured JSON telemetry from the API and Worker.
   - Verify **CloudWatch → Alarms** shows all **10/10 alarms** in green **`OK`** state.

## 3. Live Product Verification (Live Demo & Video)

- **Live Production / Demo URL:** [https://app.khaothiai.xyz/](https://app.khaothiai.xyz/)
- **Demo Walkthrough Video:** *(Attach the team's YouTube or Google Drive end-to-end walkthrough video link before submitting to the FCAJ Portal.)*

{{% notice warning %}}
**FCAJ Submission Reminder:** Ensure the Live Demo URL is active or attach a full end-to-end demo video (Cognito login → asynchronous AI question generation via SQS/Bedrock → CloudWatch logs and alarms verification) prior to final review.
{{% /notice %}}

## 4. Troubleshooting & Lessons Learned

| Issue Encountered | Root Cause | Resolution Applied |
| :--- | :--- | :--- |
| **`redirect_mismatch` during Cognito SPA login** | Next.js Static Export enforces `trailingSlash: true`, while initial Cognito Callback URLs omitted the trailing `/`. | Standardized all Callback URLs to `.../auth/callback/` on App Client `exammaker-dev-spa`. |
| **HTTP timeouts on synchronous AI generation** | Direct Amazon Bedrock calls take 15–45 seconds, blocking API threads and timing out browser requests. | Decoupled via **Amazon SQS** (`Visibility timeout = 300s`, `Long Polling = 20s`) plus **DLQ** (`maxReceiveCount = 3`). |
| **AWS Budgets showing `$0` despite active usage** | Filtering net post-credit costs masked the real burn rate until AWS Credits ran out. | Switched aggregation to **`Unblended costs`** with 4 email alert thresholds (`50%`, `80%`, `100%`, `Forecasted 80%`). |
| **Risk of exposed DB secrets & SSH keys on EC2** | Traditional SSH keys and local `.env` files increase the credential leakage surface. | Adopted **SSM Session Manager** (port 22 closed), GitHub **OIDC**, and isolated `/exammaker-ops/dev/*` in SSM Parameter Store. |
