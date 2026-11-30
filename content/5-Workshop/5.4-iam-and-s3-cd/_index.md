---
title: "IAM Roles & S3 Artifact Bucket Setup"
date: 2026-11-29
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
aliases:
  - /5-workshop/5.9-iam-and-s3-cd/
  - /vi/5-workshop/5.9-iam-and-s3-cd/
---

In this section, we establish a keyless, SSH-free security foundation for operations and CI/CD: **3 IAM Roles** (`aem-*`) enforcing **Least Privilege / GitHub OIDC** and a **private S3 Artifact Bucket** (`aem-dev-backend-artifacts-9d07a0f131`) with a 30-day automatic expiration lifecycle rule.

---

## 1. Configure 3 IAM Roles & Permissions Policies

### Configure 3 Keyless IAM Roles (`aem-*` — 3 matches)

Open **AWS IAM → Roles** and filter by prefix `aem-` to verify all **3 project IAM Roles**:

1. `aem-exammaker-ec2-role` *(Trusted entity: `AWS Service: ec2`)*:
   - Attaches `AmazonSSMManagedInstanceCore` for SSH-free administration via **SSM Session Manager** (port 22 remains closed).
   - Scoped inline Least Privilege policies grant access strictly to Amazon SQS (`exammaker-dev-ai-jobs`), two Amazon Bedrock models (`Claude Haiku 4.5` and `Claude Sonnet 4.6`), Cognito, read-only SSM Parameter Store under `/exammaker/dev/*`, and S3 Artifact Bucket downloads.
2. `aem-github-backend-deploy-role` *(Trusted entity: `OIDC token.actions.githubusercontent.com`)*:
   - Trust Policy is locked to the `main` branch of the GitHub repository to upload backend artifacts to S3 and trigger deployments via **SSM Run Command**.
3. `aem-github-frontend-deploy-role` *(Trusted entity: `OIDC token.actions.githubusercontent.com`)*:
   - Trust Policy is locked to the `main` branch to sync the Next.js Static Export to the Frontend S3 Bucket and trigger CloudFront invalidations.

<img src="/fcj-workshop-template/images/5-Workshop/5.9-iam-and-s3-cd/18.png" alt="Verify all 3 aem IAM roles in AWS IAM">

## 2. Create Private S3 Artifact Bucket

### Step 1: Create the Backend Release Artifact S3 Bucket

1. Open **Amazon S3 → Create bucket**.
2. Configure the bucket identity:
   - **AWS Region:** `Asia Pacific (Singapore) ap-southeast-1`
   - **Bucket type:** `General purpose` · **Namespace:** `Global namespace`
   - **Bucket name:** `aem-dev-backend-artifacts-9d07a0f131`

<img src="/fcj-workshop-template/images/5-Workshop/5.9-iam-and-s3-cd/19.png" alt="Create private S3 artifact bucket in ap-southeast-1">

### Step 2: Enforce Block All Public Access, SSE-S3 & 30-Day Lifecycle

- **Object Ownership:** `ACLs disabled (recommended)` (`Bucket owner enforced`).
- **Block Public Access:** `Block all public access = Enabled` (100% private).
- **Default encryption:** `SSE-S3 (AES-256)` (**$0**).
- **Lifecycle rule:** automatically expire old build artifacts after `30 days` to avoid unnecessary storage accumulation.

<img src="/fcj-workshop-template/images/5-Workshop/5.9-iam-and-s3-cd/19.2.png" alt="Configure ACLs disabled, Block all public access, and SSE-S3">

## 3. Verification via AWS CLI

```bash
# Run the automated verification script for 3 IAM Roles & S3 Artifact Bucket
./infra/deploy/verify-backend-cd.sh

# Or list all project IAM Roles with prefix aem-
aws iam list-roles --query 'Roles[?starts_with(RoleName, `aem-`)].RoleName'
```

> **Tip — Zero Long-Lived Credentials & No Open SSH Port 22:**
>
> - Server administration runs exclusively over **SSM Session Manager** (`AmazonSSMManagedInstanceCore`), keeping port 22 closed.
> - GitHub Actions CI/CD authenticates via **OIDC Federation** scoped strictly to the `main` branch, completely eliminating static AWS Access Keys.
