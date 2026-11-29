---
title: "Blog 2: Introducing AI Exam Maker"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# INTRODUCING AI EXAM MAKER: AI-ASSISTED QUESTION GENERATION AND EXAM MANAGEMENT ON AWS

## Introduction

AI Exam Maker is a web-based platform that supports the creation, management, and use of question banks and examinations. The system is designed for different user roles, including administrators, department staff, and teachers. In addition to normal question-management functions, the platform can send long-running AI generation requests to a background worker so that users do not have to keep an HTTP request open while Amazon Bedrock processes the request.

The architecture separates the user interface, application API, data layer, asynchronous processing, and monitoring. This separation makes each part easier to deploy, secure, troubleshoot, and improve independently.

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog2-architecture.jpg" alt="AI Exam Maker architecture on AWS" style="width: 100%; max-width: 1200px; height: auto;">
<figcaption>Figure 1: High-level architecture of the AI Exam Maker system on AWS.</figcaption>
</figure>

## Architecture objectives

The design focuses on the following objectives:

- Provide a browser-based frontend for users to access the platform.
- Authenticate users through Amazon Cognito and enforce application permissions in the backend.
- Store structured business data in PostgreSQL on Amazon RDS.
- Handle AI generation as an asynchronous job so normal API requests remain responsive.
- Use Amazon S3 and CloudFront to distribute the frontend efficiently.
- Run the API and worker on Amazon EC2 with IAM roles instead of long-lived AWS access keys.
- Collect logs, metrics, and alarms so the team can observe the system and react to failures.

## High-level request flow

When a user opens the application, the frontend is delivered through CloudFront from the frontend S3 bucket. The user signs in through the Cognito User Pool. After successful authentication, Cognito returns tokens to the frontend, and the frontend includes the access token in requests sent to the backend API.

The backend validates the token and checks the user's application permissions and status before executing a business operation. For short operations, the API reads or updates data in RDS and returns a response. For long-running AI operations, the API creates a job record and sends a message to Amazon SQS. The request can then return quickly with the job identifier while the worker completes the remaining steps in the background.

## Frontend delivery with Amazon S3 and CloudFront

The frontend is compiled into static HTML, CSS, JavaScript, and other assets. These release files are uploaded to an Amazon S3 bucket. CloudFront acts as the public distribution layer and serves the files to users with caching and edge delivery.

This arrangement keeps the frontend independent from the API server. A frontend release can be deployed without rebuilding the backend, while CloudFront provides a single public entry point for the web application. The deployment workflow uses GitHub Actions to build the frontend and publish the release files to S3.

## User authentication with Amazon Cognito

Amazon Cognito provides the user directory and authentication flow. Users sign in through the Cognito User Pool, and the frontend receives the tokens required for authenticated API requests.

The backend does not rely on the presence of a token alone. It validates important token properties such as the issuer, client identifier, expiration, and token type. It then checks the effective permissions and account status in the application database. This second check allows the application to disable or change permissions without treating a token as the complete source of authorization truth.

## Backend API on Amazon EC2

The backend API runs on an Amazon EC2 instance. It exposes endpoints for user management, catalogs, questions, exams, AI jobs, and other application operations. The API is the main coordination point between the frontend, database, queue, and AWS AI service.

The EC2 instance uses an instance profile and IAM permissions to access the AWS resources required by the application. This avoids placing permanent access keys in source code or server configuration. The backend can therefore call services according to the permissions assigned to its role, while unnecessary access remains unavailable.

## PostgreSQL data layer with Amazon RDS

Amazon RDS for PostgreSQL stores the application's structured data. Typical data includes users, roles, permissions, catalogs, questions, exam versions, AI job records, and audit logs.

Keeping PostgreSQL in RDS instead of on the EC2 host gives the database a separate operational boundary. The team can manage backups, snapshots, maintenance, and recovery independently from application deployment. The API and worker both use the database as the durable source of business state.

## Asynchronous processing with Amazon SQS and the worker

AI generation can take longer than a normal web request. To avoid making the user wait for the whole process, the API follows a job-based flow:

1. The user submits an AI generation request from the frontend.
2. The API validates the request, checks permission and quota, and creates an AI job in the `Queued` state.
3. The API sends a message containing the job identifier and required parameters to Amazon SQS.
4. The worker running on EC2 receives the message and changes the job state to `Running`.
5. The worker calls Amazon Bedrock, validates the response, and stores the draft questions in RDS.
6. The worker updates the job to `Succeeded` or `Failed`, including error information when processing cannot finish.
7. The frontend reads the job status and displays the result for the user to review.

SQS separates the request path from the processing path. It can absorb temporary bursts, while retry and failure handling prevent a transient service problem from immediately losing the job.

## AI question generation with Amazon Bedrock

Amazon Bedrock is used by the worker to generate draft question content based on the request sent by the user. The worker is responsible for preparing the prompt, selecting an approved model, handling the response, and writing the result to the application database.

The generated content is treated as a draft rather than an automatically published exam question. The application keeps the job state and generated data so that users can review, edit, and approve the result according to the project's business process. This also gives the team a place to apply validation, cost controls, and error handling.

## Monitoring and runtime configuration

Amazon CloudWatch collects logs and metrics from the API, worker, and AWS resources. These signals help the team investigate failed requests, slow jobs, queue problems, and instance health.

Amazon SNS can notify the team when an alarm is triggered, such as when a worker heartbeat or another operational metric stops meeting its threshold. Runtime configuration is kept outside the source code, using managed configuration such as Parameter Store where appropriate. This reduces the risk of committing environment-specific values or sensitive settings to the repository.

## Deployment and security with GitHub Actions and IAM/OIDC

GitHub Actions is used to build and deploy the frontend and backend. The workflows authenticate to AWS through GitHub's OIDC identity provider and assume dedicated IAM roles. The trust policies restrict the roles by repository, branch, and workflow conditions so that an unrelated workflow cannot use the deployment permissions.

The frontend deployment role is used for frontend release files and the backend deployment role is used for backend artifacts and deployment operations. This separation follows least privilege and makes it easier to review which workflow can access which AWS resources.

## Why this architecture fits the project

The architecture matches the different workloads in AI Exam Maker:

- Static files are handled by S3 and CloudFront.
- Identity is handled by Cognito.
- Synchronous business operations are handled by the EC2-hosted API.
- Durable relational state is handled by RDS PostgreSQL.
- Long-running AI work is handled by SQS, the EC2 worker, and Bedrock.
- Operational visibility is provided by CloudWatch and SNS.
- Deployment access is controlled by IAM roles and GitHub OIDC.

Because these responsibilities are separated, a change in one area does not require redesigning the entire system. For example, the frontend can be released independently, the worker can be restarted without losing the durable job record, and database snapshots can be created before a migration or deployment that changes the schema.

## Conclusion

AI Exam Maker combines AWS services into a layered architecture for identity, frontend delivery, API processing, data storage, asynchronous AI generation, and operations. Cognito protects access, S3 and CloudFront deliver the frontend, EC2 runs the API and worker, RDS stores the durable state, SQS connects the API to background processing, and Bedrock provides AI-assisted question generation. CloudWatch, SNS, Parameter Store, IAM, and GitHub OIDC complete the operational and security foundation.

This structure gives the project a clear path for controlled deployment and future growth while keeping security, reliability, and maintainability visible in the design.
