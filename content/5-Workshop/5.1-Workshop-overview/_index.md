---
title : "Overview, Architecture & Cost"
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
aliases:
  - "/en/5-workshop/5.1-section/"
---

### 1. Introducing AI Exam Maker

**AI Exam Maker** helps Vietnamese high school teachers prepare questions and exams with AI. Teachers choose a subject, grade, chapter, question type, and cognitive level. Generated content enters a draft workflow so teachers can check it before review and approval.

The project combines **Next.js, ASP.NET Core .NET 10, and PostgreSQL** with AWS services. It connects question generation, a reusable question bank, exam composition, review, and export while keeping academic decisions with human reviewers.

This workshop explains the project's architecture and deployment flow within the FCJ/FCAJ program. It is based on [repository revision `27c2ce7`](https://github.com/flwndyy/new-ai-exam-maker/tree/27c2ce71d8734176ac7d836255caf5087e4d9825) and the architecture diagram supplied by the team.

---

### 2. Workshop Objectives

By completing the practical sections from `5.3` through `5.12`, readers will be able to:
- Build a foundational VPC separating Public and Private Subnets with least-privilege Security Groups and zero NAT Gateway costs.
- Explain how a static frontend, .NET 10 API, and .NET 10 Worker run together on a single `t4g.small` EC2 instance administered exclusively via SSM Session Manager (with SSH port 22 closed).
- Distinguish HTTPS web delivery (Nginx), asynchronous AI processing (SQS + DLQ + Amazon Bedrock), and keyless CI/CD deployment traffic (GitHub OIDC → S3 → SSM Run Command → EC2).
- Configure and verify Amazon Cognito (PKCE + 3 RBAC groups), private RDS PostgreSQL 16, and the 33 standardized SSM Parameter Store parameters (`31` under `/exammaker/dev/*` + `2` under `/exammaker-ops/dev/*`).
- Inspect CloudWatch Logs, 10 CloudWatch Alarms, SNS notifications, and AWS Budgets (\$200/Quarter) financial guardrails.

---

### 3. AWS Architecture & Dependency-Ordered Implementation Map

![AI Exam Maker AWS architecture numbered 1–16: Cognito, Nginx, API and worker on EC2, SQS, Bedrock, RDS PostgreSQL, Parameter Store, CloudWatch and CI/CD through S3 and SSM]({{< relurl "images/workshop-evidence/5.1-workshop-overview/01-ai-exam-maker-aws-architecture-numbered-116-cognito-nginx-api-and-worker.png" >}})

*Figure 1. AI Exam Maker architecture supplied by the project team, numbered 1–16. EC2 `t4g.small` (ARM64) hosts the frontend, API, and worker; RDS PostgreSQL 16 uses `db.t4g.micro`, Single-AZ.*

Application infrastructure is located in **`ap-southeast-1` (Singapore)**. EC2 runs in a public subnet with an Elastic IP (`<ELASTIC_IP>`), while RDS runs in 2 private subnets. The application domain (`app.<your-domain>`) points to the Elastic IP, and Nginx terminates HTTPS using a Let's Encrypt certificate.

| AWS Component | System Responsibility | Workshop Section |
| :--- | :--- | :--- |
| **VPC, Subnets, Route Tables & Security Groups** | Separate the public EC2 layer (`aem-public-a`) from the private database layer (`aem-private-a/b`) with `0` NAT Gateways and SSH port 22 closed. | **Section 5.3** |
| **IAM Roles, GitHub OIDC & S3 Artifact Buckets** | Eliminate static AWS keys via OIDC federation; provision `aem-exammaker-ec2-role` and 2 private S3 buckets for frontend/backend releases. | **Section 5.4** |
| **Amazon RDS PostgreSQL 16** | Persist users, catalog data, questions, exam versions, snapshots, jobs, and audit logs (`exammaker-dev-pg`, `db.t4g.micro`, Single-AZ, private subnets). | **Section 5.5** |
| **Amazon SQS & Dead-Letter Queue** | Decouple AI generation jobs from HTTP requests (`exammaker-dev-ai-jobs` & `exammaker-dev-ai-jobs-dlq`, 300s visibility, 20s Long Polling). | **Section 5.6** |
| **Amazon Cognito** | Provide Authorization Code + PKCE sign-in (`exammaker-dev-users`, `exammaker-dev-spa`, 3 RBAC groups `admin`, `head`, `teacher`, self-registration off). | **Section 5.7** |
| **SSM Parameter Store & AWS KMS** | Centralize 33 standardized parameters (`31` application parameters under `/exammaker/dev/*` + `2` KMS-encrypted operational secrets under `/exammaker-ops/dev/*`) on the Standard tier (\$0). | **Section 5.8** |
| **EC2 `t4g.small`, EBS `gp3`, Elastic IP & SSM** | Host Nginx, static frontend, .NET API, and .NET Worker on `aem-exammaker-ec2` (`30 GiB gp3`), managed via SSM Fleet Manager / Session Manager. | **Section 5.9** |
| **Nginx HTTPS Delivery & GitHub Actions CI/CD** | Serve Next.js static export, proxy `/api/*`, and deploy via `GitHub Actions → S3 → SSM Run Command → EC2` with 5-release symlink rollback. | **Section 5.10** |
| **CloudWatch Logs, Metrics, 10 Alarms & SNS** | Collect 7-day logs (`/exammaker/dev/app`), extract 4 Metric Filters, evaluate 10 Standard Alarms, and send email alerts via `exammaker-dev-alerts`. | **Section 5.11** |
| **AWS Budgets (\$200/Quarter)** | Track real gross spend via `Unblended costs` (`exammaker-200usd-budget`) across 4 email alert thresholds (`50%`, `80%`, `100%`, `Forecasted 80%`). | **Section 5.12** |

The current deployment intentionally excludes CloudFront, ALB, NAT Gateway, and RDS Multi-AZ to fit the **USD 200** credit budget. Persistent application data stays in Singapore, while Bedrock `global.*` inference profiles may route AI processing to other regions—teachers are warned not to include personal data or copyrighted material in AI notes.

---

### 4. Main Application Flow

1. **Sign in:** Cognito authenticates the teacher. The API validates the access token and internal user account, then checks role, department, and ownership.
2. **Request questions:** The teacher selects generation criteria. The API checks permissions and request quota, creates a `Queued` job, and sends its `jobId` to SQS. The frontend polls for progress.
3. **Generate:** The worker claims the job to prevent duplicate processing, checks token limits before each Bedrock call, then parses and validates the output.
4. **Filter & verify:** Duplicate questions are dropped within the batch or against the bank in the same subject/chapter. Optional answer verification covers multiple-choice, true/false, and short-answer questions; essays require human assessment.
5. **Review drafts:** AI questions are stored as `Draft`. The teacher checks content, answers, and explanations, marks them as reviewed, and submits them.
6. **Approve questions:** A department head in the same department, or an administrator, approves or returns them with feedback. Authors cannot review their own work.
7. **Compose & review an exam:** The teacher submits a version using `Approved` questions. Submission captures an immutable content snapshot and hash.
8. **Publish & export:** An administrator publishes the approved version. Access rules separate the student sheet from the answer key and explanations; browser printing provides PDF export with KaTeX math rendering.

---

### 5. Deployment, Operations & Cost Summary

**CI/CD Flow:** `GitHub Actions → S3 → SSM Run Command → EC2 → Nginx`

- When changes reach `main`, the frontend workflow builds Next.js into `out/`, packages a release with a SHA-256 checksum, uploads it to private S3, and instructs EC2 via SSM to download, verify, extract, and switch the `current` symlink (retaining up to **5 releases** for fast rollback).
- A separate backend workflow publishes the API and Worker for `linux-arm64` with an EF Core migration bundle through S3 and SSM.
- **Budget & Cost Control (2-Month Estimate — aligned with the project specification):**

| Item | Estimation Basis | USD/Month | USD/2 Months |
| :--- | :--- | ---: | ---: |
| **EC2** | `t4g.small`, ~480 hours/month (16 hours/day) | 10.18 | 20.36 |
| **EBS** | `gp3`, 30 GB | 2.88 | 5.76 |
| **Public IPv4 / Elastic IP** | 1 address, billed even while EC2 is stopped | 3.65 | 7.30 |
| **RDS PostgreSQL** | `db.t4g.micro`, Single-AZ, ~480 hours/month | 9.60 | 19.20 |
| **RDS storage & backup** | 20 GB storage plus estimated snapshot allowance | 3.24 | 6.48 |
| **S3** | Small-scale release artifact storage and deployment requests | 0.40 | 0.80 |
| **Cognito** | Expected within Essentials free tier at demo scale | 0.00 | 0.00 |
| **SQS & DLQ** | Expected within the 1 million free requests/month allowance | 0.00 | 0.00 |
| **CloudWatch** | Allowance for logs (7-day retention), metrics, and alarms | 1.50 | 3.00 |
| **Bedrock** | ~500 dev jobs (\$0.024/job) and 100 demo jobs (\$0.072/job)/month | 19.20 | 38.40 |
| **Operating Subtotal** | | **50.65** | **101.30** |
| **Domain** | One-time allowance for custom domain registration | — | 10.00 |
| **Contingency Reserve** | Buffer for higher traffic, token usage, runtime hours, or variances | — | 45.00 |
| **Total Estimate** | | | **156.30** |
| **AWS Credit Ceiling** | | | **200.00** |
| **Remaining Credit Buffer** | | | **43.70** |

  - **24/7 EC2 & RDS Scenario (730 hours/month):** EC2 increases by ~**\$10.60** and RDS increases by **\$10.00**, bringing the 2-month total estimate to **\$176.90** (including the \$45.00 contingency reserve), leaving **\$23.10** below the **\$200.00** ceiling. Application quotas (10 requests/user/day, max 10 questions/request), token ceilings (100,000 tokens/user/day, 500,000 tokens/day system-wide), AWS Budgets (`Quarterly` \$200.00 — chosen because AWS Budgets only supports standard `Daily`/`Monthly`/`Quarterly`/`Annually` cycles without a native 2-month period, allowing a single `Quarterly` budget to govern the full 2-month development and demo window), and complete post-demo teardown (Section 5.14) keep spending strictly under control.

---

### 6. Scope, Implementation Status & References

This workshop covers exam preparation and export on AWS. Online exam delivery, student submissions, and automatic grading are out of scope.

- [Project context: scope, workflow, and architecture](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/context.md)
- [AWS runbook: networking, EC2, RDS, DNS, and HTTPS](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/aws-runbook.md)
- [Frontend CI/CD through S3, SSM, and EC2](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/aws-o7-frontend-cicd.md)
- [Worker generation, deduplication, and verification](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/backend/src/ExamMaker.Application/Ai/Worker/AiJobProcessor.cs)
- [Question review](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/a6-question-workflow.md) and [exam versions, snapshots, and publishing](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/a7-exam-workflow.md)
