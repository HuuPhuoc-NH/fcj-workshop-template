---
title: "Workshop: Deploying AWS Infrastructure for the AI Exam Maker Platform"
menuTitle: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

#### Overview

In this workshop, we architect, provision, validate, and tear down the end-to-end cloud infrastructure on **AWS (`ap-southeast-1` — Singapore)** for **AI Exam Maker** — an AI-assisted question bank and exam authoring platform — aligned with the **AWS Well-Architected Framework** (Least Privilege IAM, zero NAT Gateways, no open SSH port 22, zero long-lived Access Keys on EC2 or in CI/CD) within a **$200.00/Quarterly** budget ceiling.

All hands-on implementation sections from **`5.3` through `5.12`** are deduplicated and ordered strictly by **AWS resource dependencies** (starting from foundational VPC networking and Security Groups, IAM/OIDC & S3 artifact storage, RDS PostgreSQL, SQS queues, Cognito authentication, SSM Parameter Store configuration, EC2/SSM runtime, Domain HTTPS & CI/CD delivery, to CloudWatch/SNS observability and AWS Budgets cost guardrails).

#### Overall AWS Architecture Diagram

![AWS Architecture Diagram of AI Exam Maker numbered 1–16: Cognito, Nginx, API & Worker on EC2, SQS, Bedrock, RDS PostgreSQL, Parameter Store, CloudWatch, and CI/CD via S3 & SSM]({{< relurl "images/workshop-evidence/5.1-workshop-overview/01-ai-exam-maker-aws-architecture-numbered-116-cognito-nginx-api-and-worker.png" >}})

*Figure 1. End-to-end AWS architecture diagram of AI Exam Maker (numbered 1–16) deployed in ap-southeast-1 (Singapore), combining Next.js static frontend, .NET 10 API & Worker, SQS, Bedrock, RDS PostgreSQL, and CI/CD via GitHub OIDC & SSM.*

#### Workshop Structure (FCAJ Standard)

1. [5.1. Overview, Architecture & Cost](5.1-workshop-overview/)
2. [5.2. Prerequisites](5.2-prerequisites/)
3. [5.3. Foundation Network: VPC, Subnets, Route Tables & Security Groups](5.3-foundation-network/)
4. [5.4. IAM Roles, GitHub OIDC & S3 Artifact Buckets Setup](5.4-iam-and-s3/)
5. [5.5. Amazon RDS PostgreSQL 16 Database Setup](5.5-rds-postgresql/)
6. [5.6. Amazon SQS & Dead-Letter Queue Setup](5.6-sqs-and-dlq/)
7. [5.7. Amazon Cognito User Pool, SPA PKCE & RBAC Verification](5.7-cognito/)
8. [5.8. Centralized Configuration with SSM Parameter Store](5.8-ssm-parameter-store/)
9. [5.9. EC2, Encrypted EBS, Elastic IP & SSM Runtime](5.9-ec2-ssm-runtime/)
10. [5.10. Domain, HTTPS Delivery (Nginx) & GitHub Actions CI/CD](5.10-domain-and-cicd/)
11. [5.11. Amazon SNS Alerts & CloudWatch Monitoring Setup](5.11-cloudwatch-and-sns/)
12. [5.12. Cost Control with AWS Budgets (\$200/Quarter)](5.12-aws-budgets/)
13. [5.13. Testing, Validation & Operational Evidence](5.13-operational-evidence/)
14. [5.14. Clean up](5.14-cleanup/)

Workshop content is reused with permission from [the workshop by Tran Gia Bao](https://trangiabao2005.github.io/AWS-Workshop/5-workshop/), source revision `e6cb406`.
