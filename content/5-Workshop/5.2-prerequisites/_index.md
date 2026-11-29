---
title: "Prerequisites"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# PREREQUISITES

Before provisioning each AWS service in sections **5.3 → 5.9**, verify that the account, baseline networking, IAM permissions, and local tooling prerequisites are in place.

## 1. AWS Account, Region & IAM Permissions

- **AWS Account:** Active AWS account with a dedicated project budget and billing alerts.
- **Target AWS Region:** `ap-southeast-1` (Asia Pacific — Singapore), selected for the team's Vietnam-based users.
- **Deployment Permissions:** An IAM user or role with the least-privilege permissions required for Cognito, RDS, SQS, SSM, CloudWatch, SNS, Budgets, IAM, S3, EC2, and Bedrock. Never use the AWS Root Account for daily operations.
- **Amazon Bedrock Model Access:** Confirm that the approved Bedrock model or inference profile is enabled in the intended Region before testing AI generation. The exact model identifier must match the backend configuration.
- **GitHub OIDC:** The repository must be trusted by the frontend and backend deployment roles. The trust policy must restrict repository, branch, and workflow.

> **Info**  
> This repository is public. Do not put account IDs, access keys, passwords, client secrets, connection strings, public IPs, or unredacted ARNs in screenshots or Markdown.

## 2. Baseline VPC & Compute Infrastructure

Ensure the foundational network resources exist in `ap-southeast-1`:

- **VPC:** The project VPC with the approved CIDR and route tables.
- **Private subnets:** Subnets reserved for RDS and other resources that should not be directly reachable from the Internet.
- **Public application subnet:** Subnet for the demonstration EC2 instance, Elastic IP, Nginx, frontend fallback, API, and worker.
- **RDS security group:** Allows PostgreSQL TCP `5432` only from the backend EC2 security group.
- **EC2 security group:** Allows only the required HTTP/HTTPS paths. SSH port `22` should remain closed when administration is performed through Systems Manager Session Manager.
- **Compute:** The project EC2 instance is running, has an instance profile, and is registered as an online managed node in Systems Manager.
- **Database:** The RDS PostgreSQL instance is available and reachable from the backend path.

> **Image placeholder — `5.2-01-region-and-resources.png`**  
> Capture the Region and the main VPC/EC2/RDS resources. Redact account IDs, public IPs, private hostnames, and full ARNs.

## 3. CLI & Local Development Tooling

Install and verify the following tools locally, or use AWS CloudShell:

```bash
# Verify AWS CLI v2 and the active AWS identity
aws --version
aws sts get-caller-identity

# Verify Git, .NET 10 SDK, and Node.js for the project
git --version
dotnet --version
node --version
```

> **Info**  
> Configure the AWS CLI with a non-root profile or use AWS IAM Identity Center/SSO. The default Region should be `ap-southeast-1`. Do not paste access keys into the Workshop, terminal screenshots, GitHub, or source code.

## 4. Repository and evidence checklist

- [ ] GitHub repository is accessible to the team.
- [ ] Frontend and backend workflows exist and use the expected variable names.
- [ ] Cognito, RDS, SQS, SSM, CloudWatch, SNS, S3, EC2, IAM, and Bedrock are in the intended Region or have an explicit cross-Region decision.
- [ ] EC2 is Running and Systems Manager is Online.
- [ ] RDS is Available.
- [ ] The project architecture image is ready for section 5.1.
- [ ] All evidence screenshots are redacted before upload.
