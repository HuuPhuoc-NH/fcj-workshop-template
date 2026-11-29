---
title: "Blog 2"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# AI EXAM MAKER ARCHITECTURE ON AWS

AI Exam Maker is a system that helps schools create, manage, and use question banks. Its architecture separates the frontend, backend, database, and asynchronous processing components. This gives each component a clear responsibility and makes the system easier to deploy, operate, and scale.

## Architecture goals

- Provide a web interface for teachers, department heads, and administrators.
- Authenticate users with Amazon Cognito and enforce authorization in the backend.
- Store business data in PostgreSQL on Amazon RDS.
- Put AI question-generation tasks into a queue for background processing.
- Deploy the static frontend to S3 and serve it through CloudFront.
- Run the API and worker on EC2 and use IAM roles instead of long-lived access keys.

## Main request flow

Users access the frontend and sign in through Amazon Cognito. The frontend sends requests to the backend API. The API validates the access token, reads the user's role and status, and then executes the business operation or creates an AI job.

Long-running jobs are placed in Amazon SQS. The worker on EC2 reads each message, calls Amazon Bedrock to generate content, and stores the result and job status in RDS. The queue prevents the user's HTTP request from waiting for the entire AI process.

## Architecture components

### Users and Amazon Cognito

Users sign in through a Cognito User Pool. The frontend receives tokens and sends an access token with API requests. The backend validates the issuer, client, expiration, and `token_use`, then reads the effective application permissions from the database. The token alone does not determine every application permission.

### Frontend on Amazon S3 and CloudFront

The frontend is built into static files and uploaded to Amazon S3. CloudFront distributes the content to users with lower latency. When a fallback is required, CloudFront can route the appropriate request to the configured origin.

### Backend API on Amazon EC2

The .NET backend runs on EC2 and provides APIs for user management, catalogs, questions, exams, and other business operations. The EC2 instance uses an instance profile to call the AWS services it needs, avoiding access keys in source code or configuration files.

### PostgreSQL on Amazon RDS

RDS PostgreSQL stores users, permissions, catalogs, questions, exam versions, AI jobs, and audit logs. Keeping the database separate from the API host centralizes data management and supports backups, snapshots, and recovery procedures.

### Amazon SQS and the worker

The API creates a job in the `Queued` state and sends a message to SQS. The worker receives the message, processes it with retry handling, and updates the state to `Running`, `Succeeded`, or `Failed`. The queue absorbs bursts of requests and separates slow processing from the HTTP request path.

### Amazon Bedrock

The worker invokes approved models in Amazon Bedrock to help generate draft questions. Results are not sent directly to users; they go through job tracking, validation, and the appropriate review workflow. This keeps quality and cost under control.

### CloudWatch, SNS, and Parameter Store

CloudWatch collects logs and metrics from the API, worker, and infrastructure. SNS can notify the team when a metric crosses a threshold. Parameter Store holds runtime configuration such as connection strings, queue URLs, and service settings; sensitive values are not committed to the repository.

### GitHub Actions and IAM/OIDC

GitHub Actions builds the frontend or backend and deploys it to AWS. The workflow uses OIDC to assume an IAM role restricted by repository, branch, and workflow conditions in the trust policy. This avoids storing long-lived AWS access keys in GitHub.

## AI question-generation flow

1. The user selects a subject, topic, grade, and question count.
2. The API checks authorization, quota, and request validity.
3. The API creates an AI job in the `Queued` state and sends its `jobId` to SQS.
4. The worker receives the message, calls Bedrock, and stores draft questions in RDS.
5. The user reviews and edits the result.
6. A question continues to the next workflow stage only after the required business checks are satisfied.

## Security and operations

The architecture applies least-privilege IAM, avoids access keys on EC2, restricts OIDC roles by workflow and branch, and keeps sensitive runtime configuration outside the source code. Asynchronous tasks have explicit states and retry handling. Logs, metrics, alarms, and RDS snapshots help the team monitor the system and prepare for failures.

## Conclusion

AI Exam Maker uses AWS services according to clear responsibilities: Cognito for identity, S3 and CloudFront for the frontend, EC2 for the API and worker, RDS for data, SQS for asynchronous processing, Bedrock for AI, and CloudWatch/SNS for observability. This separation makes the system easier to understand, deploy, and extend as the number of users and AI jobs grows.

## Architecture diagram

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog2-architecture.jpg" alt="AI Exam Maker architecture on AWS" style="width: 100%; max-width: 1200px; height: auto;">
<figcaption>Figure 1: High-level architecture of AI Exam Maker on AWS.</figcaption>
</figure>
