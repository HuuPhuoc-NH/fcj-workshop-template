---
draft: true
title: "System architecture"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

# System architecture

## Architecture overview

The project is organized into a public web layer, an application layer, a data layer, and an asynchronous AI-processing layer. The frontend is delivered from S3 through CloudFront when the distribution path is available. The current fallback path serves the release from EC2 through Nginx. The backend API and worker run on EC2, while RDS stores durable state.

> **Image placeholder — `5.3-01-project-architecture.png`**  
> Insert the final `Architectural` project diagram here. The diagram should show Cognito, S3/CloudFront or fallback, EC2 API/worker, RDS PostgreSQL, SQS, Bedrock, CloudWatch/SNS, SSM, and IAM/OIDC.

## Main request flow

1. A user requests the frontend over HTTPS.
2. The frontend authenticates through Cognito.
3. The frontend sends an access token with API requests.
4. The API on EC2 validates the token and checks application permissions in RDS.
5. Short operations read or update PostgreSQL directly.
6. Long-running AI operations create a job and publish a message to SQS.
7. The worker consumes the job, calls Bedrock, validates the result, and writes it to RDS.
8. CloudWatch receives logs and metrics from the application and infrastructure.

## Main components

| Component | Responsibility |
| --- | --- |
| Cognito | User Pool authentication and token issuance |
| S3 | Frontend release and backend artifact storage |
| CloudFront | Preferred public distribution for frontend files |
| Nginx on EC2 | Current fallback delivery path when CloudFront is unavailable |
| EC2 API | Synchronous application operations |
| EC2 worker | Background AI job processing |
| RDS PostgreSQL | Users, permissions, questions, exams, jobs, and audit data |
| SQS | Durable handoff between API and worker |
| Bedrock | AI-assisted draft question generation |
| CloudWatch/SNS | Logs, metrics, alarms, and notifications |
| SSM/Parameter Store | Controlled administration and runtime configuration |
| IAM/OIDC | Least-privilege AWS access and GitHub deployment trust |

## Network and security boundary

The VPC and security groups define which resources can communicate. The public entry point should expose only the required web path. The database should not be opened broadly to the Internet; its access should be limited to the application security group and the required administrative path.

The EC2 instance uses an instance profile rather than hard-coded AWS keys. GitHub Actions uses OIDC to assume separate frontend and backend deployment roles. This reduces credential exposure and makes the allowed repository, branch, and workflow explicit in the trust policy.

## Evidence checklist

- [ ] Final architecture diagram.
- [ ] EC2 and RDS resource relationship.
- [ ] VPC/subnet/security-group evidence with sensitive values redacted.
- [ ] SQS and Bedrock connection represented in the diagram or related screenshots.
- [ ] No image shows passwords, tokens, access keys, or unnecessary full ARNs.
