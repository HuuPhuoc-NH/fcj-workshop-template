---
title : "Prerequisites"
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
aliases:
  - "/en/5-workshop/5.2-section/"
---

Before provisioning each AWS service sequentially in sections **`5.3` → `5.12`**, verify that the following AWS account, Amazon Bedrock model access, custom domain / GitHub repository, and local tooling prerequisites are ready.

---

### 1. AWS Account, Region & Permissions (IAM & Bedrock)

* *AWS Account:* Active AWS account with dedicated project budget tracking (**`\$200.00/Quarterly`** ceiling).
* *Target AWS Region:* `ap-southeast-1` (Asia Pacific — Singapore) for lowest network latency to users in Vietnam.
* *Deployment Permissions:* Initial operator provisioning uses **AWS CloudShell** or short-lived administrative SSO / CLI sessions with permissions across VPC, IAM, S3, RDS, SQS, Cognito, SSM, EC2, CloudWatch, SNS, Budgets, and Bedrock (while the EC2 runtime and GitHub Actions CI/CD pipelines use **zero long-lived AWS Access Keys**). **Never use the AWS Root Account** for daily operations.
* *Amazon Bedrock Model Access:* Enabled access to the 2 Claude inference profiles on **Amazon Bedrock**:
  * `global.anthropic.claude-haiku-4-5-20251001-v1:0` (cost-effective dev/test model)
  * `global.anthropic.claude-sonnet-4-6` (high-accuracy live demo model)

---

### 2. Resource Blueprint & Dependency Order (Provisioned Across `5.3` → `5.12`)

Rather than provisioning services in arbitrary order, this workshop guides you through building and verifying the entire stack from scratch following the **strict AWS technical dependency chain** (every downstream service relies on the foundational resources created before it):

| Order | Section | AWS Resource Group | Target Identifiers in AWS (`ap-southeast-1`) | Mandatory Upstream Dependency |
| :---: | :---: | :--- | :--- | :--- |
| **1** | **5.3** | **VPC, Subnets, Route Tables & SGs** | `aem-demo-vpc` (`10.20.0.0/16`), `aem-public-a` (`10.20.1.0/24`), `aem-private-a` (`10.20.11.0/24`), `aem-private-b` (`10.20.12.0/24`), `aem-demo-igw`, `aem-ec2-sg`, `aem-rds-sg` (**0 NAT Gateways**) | Root foundation (Must be provisioned first) |
| **2** | **5.4** | **IAM Roles, GitHub OIDC & S3 Buckets** | OIDC `token.actions.githubusercontent.com`, 3 roles (`aem-exammaker-ec2-role`, `aem-github-backend-deploy-role`, `aem-github-frontend-deploy-role`), 2 S3 buckets (`aem-dev-backend-artifacts-<unique-suffix>`, `aem-dev-frontend-artifacts-<unique-suffix>`) | Required before launching EC2 & running CI/CD |
| **3** | **5.5** | **Amazon RDS PostgreSQL 16** | `exammaker-dev-db-subnets`, `exammaker-dev-pg` (`db.t4g.micro`, `20 GiB gp3`, Single-AZ, Private Subnets) | Depends on VPC, Private Subnets & `aem-rds-sg` (**5.3**) |
| **4** | **5.6** | **Amazon SQS & Dead-Letter Queue** | `exammaker-dev-ai-jobs-dlq` & `exammaker-dev-ai-jobs` (`Visibility = 300s`, `Long Polling = 20s`, `maxReceiveCount = 3`) | DLQ created before Main Queue; outputs URLs for SSM |
| **5** | **5.7** | **Amazon Cognito & 3 RBAC Groups** | User Pool `exammaker-dev-users`, Public SPA Client `exammaker-dev-spa` (PKCE), 3 groups (`admin`, `head`, `teacher`) | Outputs `UserPoolId` & `ClientId` for SSM and Frontend |
| **6** | **5.8** | **SSM Parameter Store** | **33 standardized parameters** (`31` under `/exammaker/dev/*` + `2` under `/exammaker-ops/dev/*`) on `Standard` tier (\$0) | Depends on Endpoints/IDs from **5.4, 5.5, 5.6, 5.7** |
| **7** | **5.9** | **EC2, EBS, Elastic IP & SSM Runtime** | `aem-exammaker-ec2` (`t4g.small`, `30 GiB gp3` encrypted), `aem-exammaker-eip` (`<ELASTIC_IP>`), SSM Managed Node `Online` | Depends on Public Subnet & SG (**5.3**), IAM Role (**5.4**), SSM Params (**5.8**) |
| **8** | **5.10** | **Domain HTTPS (Nginx) & CI/CD** | DNS `app.<your-domain>` → EIP, Nginx + Certbot HTTPS on EC2, GitHub Actions deploy via S3 & SSM Run Command | Depends on OIDC/S3 (**5.4**), Cognito Callback (**5.7**), EC2/SSM (**5.9**) |
| **9** | **5.11** | **CloudWatch & Amazon SNS** | SNS `exammaker-dev-alerts`, Log Group `/exammaker/dev/app` (7-day), 4 Metric Filters, **10/10 Standard Alarms** | Depends on metrics/logs from RDS (**5.5**), SQS (**5.6**), EC2 (**5.9**), App (**5.10**) |
| **10** | **5.12** | **AWS Budgets (\$200/Quarter)** | `exammaker-200usd-budget` (`Quarterly`, `Fixed \$200.00`, `Unblended costs`, 4 email alert thresholds) | Enforces cost guardrails across **5.3 → 5.11** |

---

### 3. Custom Domain, GitHub Repository & Local Development Tooling

* *Custom Domain:* A registered domain (e.g., `<your-domain>`) to point an `A` record (`app.<your-domain>`) to the EC2 Elastic IP in Section `5.10`.
* *GitHub Repository:* Project source repository with **GitHub Actions** permissions to configure OIDC federation with AWS in Sections `5.4` and `5.10`.
* *CLI & Local Development Tools (or AWS CloudShell):*

```bash
# Verify AWS CLI v2 and active AWS identity in ap-southeast-1
aws --version
aws sts get-caller-identity --region ap-southeast-1

# Verify Git, .NET 10 SDK (Backend), and Node.js (Next.js Frontend)
git --version
dotnet --version
node -v
```

{{% notice info %}}
**Default AWS CLI Profile:** Configure `aws configure` (or `aws login` / SSO) with default region `ap-southeast-1` and output format `json` before provisioning resources and running the automated verification suite `./infra/*/verify-*.sh` in Section `5.13`.
{{% /notice %}}
