---
title: "Overview, Architecture & Cost"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# OVERVIEW, ARCHITECTURE & COST

## 1. Introducing AI Exam Maker

**AI Exam Maker** helps Vietnamese high-school teachers prepare questions and exams with AI. Teachers choose a subject, grade, chapter, question type, difficulty, and cognitive level. Generated content enters a draft workflow so teachers can check it before review and approval.

The project combines a Next.js frontend, an ASP.NET Core .NET 10 API and worker, PostgreSQL, and AWS services. It connects question generation, a reusable question bank, exam composition, review, approval, and document export while keeping academic decisions with human reviewers.

This workshop explains the project's architecture and deployment flow within the FCJ/FCAJ program. It documents the team's AWS environment, the current demonstration trade-offs, and the evidence needed to reproduce the deployment safely.

## 2. Workshop Objectives

By completing the practical sections, readers should be able to:

- Explain how the static frontend, API, and worker run together on the current EC2 demonstration environment.
- Distinguish browser traffic, asynchronous AI processing, database traffic, and deployment traffic.
- Describe the roles of Cognito, security groups, IAM, SSM Parameter Store, SQS, and RDS.
- Follow the question-generation, review, approval, and exam-version workflows.
- Check releases, logs, alarms, snapshots, and AI usage limits within the team's cost boundary.
- Use safe deployment and rollback evidence without exposing credentials.

## 3. AWS Architecture

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/5-Workshop/5.1-Workshop-overview/Architectural.jpg" alt="AI Exam Maker AWS architecture" style="width: 100%; max-width: 1200px; height: auto;">
<figcaption>Figure 1: AI Exam Maker architecture supplied by the project team.</figcaption>
</figure>

The application is deployed in `ap-southeast-1` (Singapore). The current cost-conscious demonstration uses one EC2 instance for Nginx, the static frontend, the .NET API, and the .NET worker. RDS PostgreSQL is separated into the database layer and is treated as the durable source of application state.

| Component | Responsibility |
| --- | --- |
| VPC, subnets, and Internet Gateway | Separate the public application path from the private database layer. |
| EC2 and Nginx | Serve the frontend, terminate HTTPS, proxy `/api/*`, and host the API and worker. |
| ASP.NET Core API | Authenticate requests, enforce permissions, manage questions/exams, and create AI jobs. |
| .NET Worker, SQS, and DLQ | Process AI jobs outside HTTP requests and handle retries and failures. |
| Amazon Bedrock | Generate draft questions and support optional answer verification. |
| Amazon RDS PostgreSQL | Store users, permissions, catalogs, questions, exams, jobs, snapshots, and audit logs. |
| Amazon Cognito | Provide the sign-in flow and issue user tokens. |
| S3 and GitHub Actions | Store release artifacts and build/deploy them through OIDC roles. |
| Systems Manager | Provide Session Manager administration and Run Command deployment. |
| Parameter Store and KMS | Store runtime configuration and protect encrypted values with IAM-controlled access. |
| CloudWatch and SNS | Collect logs and metrics, evaluate alarms, and notify the team. |

The current deployment intentionally does not claim CloudFront, ALB, NAT Gateway, or RDS Multi-AZ as active production components. These are possible future improvements, while the demonstration keeps the infrastructure within the team's budget and operational scope.

## 4. Main Application Flow

1. **Sign in:** Cognito authenticates the teacher. The API validates the access token and internal user account, then checks role, department, and ownership rules.
2. **Request questions:** The teacher selects generation criteria. The API checks permissions and request quota, creates a `Queued` job, and sends its `jobId` to SQS. The frontend polls for progress.
3. **Generate:** The worker claims the job to prevent duplicate processing, checks limits before each Bedrock call, then parses and validates the output.
4. **Filter and verify:** Duplicate questions are removed within the batch or against the bank in the same subject/chapter. Optional answer verification is applied according to the question type; essays require human assessment.
5. **Review drafts:** AI questions are stored as `Draft`. The teacher checks content, answers, and explanations, marks them as reviewed, and submits them.
6. **Approve questions:** A department head in the same department or an administrator approves or returns questions with feedback. Authors cannot review their own work.
7. **Compose and review an exam:** The teacher submits a version using `Approved` questions. Submission captures an immutable content snapshot and hash.
8. **Publish and export:** An administrator publishes the approved version. Access rules separate the student sheet from the answer key and explanations; browser printing provides the PDF output.

## 5. Deployment, Operations & Cost Summary

**CI/CD flow:** `GitHub Actions → S3 → SSM Run Command → EC2 → Nginx`

- The frontend workflow builds the Next.js output, packages a release with a checksum, uploads it to private S3, and instructs EC2 through SSM to download, verify, extract, and switch the `current` release.
- The backend workflow publishes the API, worker, and migration artifacts. The worker runs asynchronously and reports job state to the API/database.
- CloudWatch logs and alarms cover API, worker, queue, and instance signals. SNS can notify the team when an alarm enters the ALARM state.
- An RDS manual snapshot is created before a schema-changing migration or risky backend deployment.
- Cost control is handled through an AWS Budget, application quotas, AI token ceilings, limited demo runtime, and cleanup after the demonstration.

## 6. Scope, Implementation Status & References

This workshop covers exam preparation and export on AWS. The current scope includes authentication, question generation, human review, department approval, exam-version snapshots, deployment, monitoring, and rollback evidence. Online exam delivery, student submissions, and automatic grading are outside the current scope unless implemented in a later revision.

### Implementation status

- Frontend, API, and worker deployment flow documented.
- Cognito authentication and application authorization documented.
- RDS PostgreSQL, SQS/DLQ, Bedrock, SSM, CloudWatch/SNS, IAM/OIDC, and S3 responsibilities documented.
- Screenshot placeholders identify the evidence still needed from the AWS Console.

### References

- Project proposal and architecture diagram in this worklog.
- AWS documentation for Amazon Cognito, Amazon RDS, Amazon SQS, Systems Manager, CloudWatch, SNS, IAM, S3, and Amazon Bedrock.
- GitHub Actions workflow and OIDC trust policy for the project repository.

> **Evidence to capture for this page:** architecture diagram, EC2/RDS relationship, one successful application flow, and a redacted deployment/monitoring view.
