---
title: "Overview, Architecture & Cost"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# Overview, Architecture & Cost

## 1. Introducing AI Exam Maker

AI Exam Maker is a web platform for teachers and department staff to manage question banks, generate draft questions with AI, review content, assemble exams, and export exam documents. AI output remains a draft until a human reviews it.

> **Image placeholder — `5.1-01-ai-exam-maker-architecture.png`**  
> Insert the team's `Architectural` diagram here.

## 2. Workshop objectives

This Workshop records the real deployment boundary: Cognito authentication, S3 frontend artifacts, EC2 API and worker, RDS PostgreSQL, SQS, Bedrock, SSM, CloudWatch/SNS, IAM/OIDC, testing, and cleanup.

## 3. Architecture and cost decision

The demo uses one EC2 instance and a Single-AZ RDS PostgreSQL database to control cost. This is a demonstration trade-off, not a production high-availability claim. S3, SQS, CloudWatch, Cognito, and IAM are used according to their separate responsibilities.

## 4. Main application flow

The user signs in through Cognito, the frontend calls the API on EC2, short operations use RDS directly, and long AI requests become SQS jobs. The worker calls Bedrock, stores the result in RDS, and exposes the job status to the frontend.

## 5. Evidence

- [ ] Architecture diagram.
- [ ] Running application.
- [ ] Resource screenshots with secrets redacted.
