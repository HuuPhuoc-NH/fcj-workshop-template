---
title: "Prerequisites"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# Prerequisites and environment boundary

## Region and account

The current AWS resources are in `ap-southeast-1` (Asia Pacific — Singapore). Before capturing evidence, confirm the Region selector in the AWS Console so screenshots do not accidentally document a different environment.

> **Image placeholder — `5.2-01-region-and-account.png`**  
> Capture the AWS Console header showing the Singapore Region. Redact the account number if it is visible.

## Required resources

- A VPC with subnets and security groups.
- An EC2 instance for the backend API and worker.
- Systems Manager Fleet Manager or Session Manager access to EC2.
- An RDS PostgreSQL instance.
- S3 buckets for frontend releases and backend artifacts.
- A Cognito User Pool and App Client.
- IAM roles for EC2 and GitHub Actions OIDC.
- SSM Parameter Store or another managed runtime configuration source.
- SQS queues for asynchronous AI jobs when the worker flow is enabled.
- CloudWatch logs, metrics, and alarms; SNS may deliver alarm notifications.

## Repository and deployment prerequisites

The source repository is hosted on GitHub. GitHub Actions workflows build the frontend and backend and use repository variables for non-sensitive configuration. Sensitive values must be stored as secrets or managed configuration, never committed to Markdown or source code.

The deployment roles must trust the GitHub OIDC provider with conditions that restrict the repository, branch, and workflow. The EC2 instance must have an instance profile with only the AWS permissions needed by the running application.

## Safety rules before evidence capture

1. Do not expose passwords, access keys, client secrets, tokens, connection strings, or secret values.
2. Redact account IDs, email addresses, public IP addresses, and full ARNs unless the screenshot specifically requires a non-sensitive identifier.
3. Do not stop, reboot, delete, or modify shared resources just to obtain a screenshot.
4. Use read-only console pages whenever possible.
5. If a value is not needed to prove the step, crop or blur it.

## Evidence checklist

- [ ] Singapore Region visible.
- [ ] EC2, RDS, S3, Cognito, and Systems Manager resources exist in the intended environment.
- [ ] GitHub repository and workflow names are visible without secret values.
- [ ] No screenshot contains credentials or sensitive configuration.
