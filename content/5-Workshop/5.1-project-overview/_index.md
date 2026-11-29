---
draft: true
title: "Project overview"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# AI Exam Maker project overview

## Purpose

AI Exam Maker is a web application for Vietnamese high-school teachers and department staff. It supports the full exam-preparation flow: managing a question bank, generating draft questions with AI, reviewing and approving content, assembling exam versions, and exporting the final exam and answer documents.

The important design decision is that AI output is always treated as a draft. A teacher must review the generated content before it can be reused in an approved exam. This keeps the platform useful without removing human responsibility from assessment content.

> **Image placeholder — `5.1-01-application-home.png`**  
> Capture the running application home page. Add the image here after capture.

## Users and responsibilities

The application separates access according to the user's role and account status:

- Teachers create, review, and reuse questions and prepare exams.
- Department staff review or approve questions according to the department workflow.
- Administrators manage users, permissions, catalogs, and application configuration.

The frontend provides the user experience, while the backend is responsible for validating the request and enforcing the final application rules. A Cognito token identifies the signed-in user, but the backend also checks the user's current permissions in the database.

## Main user journey

1. The user opens the frontend and signs in through Amazon Cognito.
2. The frontend sends authenticated requests to the backend API.
3. The user selects a subject, grade, chapter, question type, difficulty, and quantity.
4. The backend validates the request and creates an AI job when generation is required.
5. The worker processes the job and stores draft questions in PostgreSQL.
6. The user reviews and edits the draft questions.
7. Approved questions can be reused to assemble a versioned examination.
8. The application can publish or export the student paper and answer document.

> **Image placeholder — `5.1-02-complete-user-flow.png`**  
> Capture one safe end-to-end flow: sign in, open the question area, submit a non-sensitive test request, and show the resulting status. Do not include passwords or tokens.

## Project scope and AWS responsibilities

- Amazon Cognito handles authentication.
- Amazon S3 stores frontend releases and deployment artifacts.
- CloudFront is the preferred frontend distribution layer when available.
- Amazon EC2 runs the API and background worker in the current demonstration environment.
- Amazon RDS for PostgreSQL stores durable business data.
- Amazon SQS separates long-running AI jobs from synchronous API requests.
- Amazon Bedrock provides AI-assisted draft question generation.
- CloudWatch and SNS support logs, metrics, and operational alerts.
- Systems Manager and Parameter Store support controlled administration and runtime configuration.
- GitHub Actions and IAM OIDC automate deployment without long-lived access keys.

## Why AWS was selected

AWS provides managed identity, object storage, relational database, queueing, AI inference, monitoring, and deployment integration. The project can demonstrate a realistic cloud architecture while keeping the current demo intentionally cost-conscious: one EC2 instance and a Single-AZ RDS configuration are used where the proposal accepts that trade-off.

## Evidence checklist

- [ ] Running application home page.
- [ ] One complete user flow.
- [ ] Architecture diagram.
- [ ] Screenshot contains no password, access key, token, secret, or unnecessary personal data.
