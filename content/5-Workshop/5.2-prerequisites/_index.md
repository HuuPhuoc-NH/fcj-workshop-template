---
title: "Prerequisites"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# PREREQUISITES

Before provisioning each AWS service in sections `5.3` → `5.9`, verify that the following account, baseline networking, IAM permission, and tooling prerequisites are in place.

## 1. AWS Account, Region & IAM Permissions

- **AWS Account:** Active AWS account with dedicated project budget tracking (`$200.00/Quarterly ceiling`).
- **Target AWS Region:** `ap-southeast-1` (Asia Pacific — Singapore) for lowest latency to users in Vietnam.
- **Deployment Permissions:** IAM User/Role with permissions across Cognito, RDS, SQS, SSM, CloudWatch, SNS, Budgets, IAM, S3, EC2, and Bedrock. **Never use the AWS Root Account for daily operations.**
- **Amazon Bedrock Model Access:** Enabled access to 2 inference profiles on **Amazon Bedrock**:
  - `global.anthropic.claude-haiku-4-5-20251001-v1:0` (cost-effective dev/test model)
  - `global.anthropic.claude-sonnet-4-6` (high-accuracy live demo model)

## 2. Baseline VPC & Compute Infrastructure

Ensure the foundational network resources exist in `ap-southeast-1`:

- **VPC:** `aem-demo-vpc` with CIDR `10.20.0.0/16` (3 subnets across 3 AZs, 0 NAT Gateways, 0 Load Balancers).
- **Private Subnets (for RDS):**
  - `aem-private-a` (`ap-southeast-1b`, CIDR `10.20.11.0/24`)
  - `aem-private-b` (`ap-southeast-1c`, CIDR `10.20.12.0/24`)
- **Security Groups:**
  - `aem-rds-sg`: allows inbound TCP `5432` strictly from the backend EC2 Security Group.
  - **EC2 Security Group:** allows only the required HTTP/HTTPS paths. SSH port `22` remains closed because administration uses SSM Session Manager.
- **Compute:** Instance `aem-exammaker-ec2` (`t4g.small`, ARM64, `30 GiB gp3` root volume) associated with Elastic IP `aem-exammaker-eip`. The public IP is intentionally omitted from this public repository.

![AI Exam Maker AWS architecture and baseline resources](/fcj-workshop-template/images/5-Workshop/5.1-Workshop-overview/Architectural.jpg)

*Figure 1. Project architecture used as the baseline for the VPC, EC2, RDS, IAM, and application prerequisites.*

## 3. CLI & Local Development Tooling

Install and verify the following tools locally, or use AWS CloudShell:

```bash
# Verify AWS CLI v2 and active AWS identity
aws --version
aws sts get-caller-identity

# Verify Git, .NET 10 SDK (Backend), and Node.js (Next.js Frontend)
git --version
dotnet --version
node -v
```

> **Info**  
> Configure `aws configure` (or `aws login` / SSO) with default Region `ap-southeast-1` and output format `json` before running any automated verification scripts such as `./infra/*/verify-*.sh`. Do not commit credentials or show them in screenshots.

## Evidence checklist

- [ ] AWS Account budget and Region verified.
- [ ] Bedrock access verified for both inference profiles.
- [ ] VPC, private subnets, security groups, EC2, and RDS verified.
- [ ] AWS CLI, Git, .NET, and Node.js versions verified.
- [ ] Optional VPC/compute screenshot captured and redacted.
