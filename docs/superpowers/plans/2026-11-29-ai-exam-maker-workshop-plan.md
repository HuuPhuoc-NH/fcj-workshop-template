# AI Exam Maker Workshop Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Replace the placeholder Workshop content with a detailed bilingual record of the real AI Exam Maker project, including safe image placeholders and an evidence checklist for AWS screenshots.

**Architecture:** Keep the existing 10 linked Workshop chapters and remove project-irrelevant draft content from the active navigation. Each chapter will explain the real project flow, show where evidence images belong, and end with the exact screenshots the student should capture.

**Tech Stack:** Hugo Markdown, bilingual `_index.md`/`_index.vi.md` pages, static image paths under `static/images/5-Workshop/`, Hugo build verification, GitHub Pages deployment.

**Spec:** The approved Workshop structure in the conversation: project overview, prerequisites, architecture, backend/RDS, Cognito, frontend fallback, CI/CD/OIDC, AI worker, testing/operations, cleanup/lessons.

## Global Constraints

- Work only in `D:\AWS\fcj-workshop-template`; do not modify `D:\AI Exam\new-ai-exam-maker`.
- Every active Workshop chapter must have English and Vietnamese content.
- Do not invent AWS resources or claim production high availability; describe the current demo architecture and its trade-offs.
- Every image location must include a caption and a corresponding item in the screenshot checklist.
- Never request or include passwords, access keys, tokens, secrets, or unredacted sensitive identifiers in screenshots.
- Existing project images may be reused; missing evidence must remain an explicit placeholder until the user captures it.

## Review Focus

- Duplicate legacy VPC Endpoint draft folders must not appear in the active navigation; verify the rendered sidebar.
- Every image path must resolve or be clearly marked as a pending placeholder; verify with a Hugo build and path scan.
- English and Vietnamese chapter numbering must remain identical from 5.1 through 5.10.
- The documented architecture must match the proposal: S3/CloudFront or fallback, Cognito, EC2, RDS PostgreSQL, SQS, Bedrock, CloudWatch/SNS, SSM, IAM/OIDC.
- Screenshot instructions must avoid exposing credentials or secrets; review every evidence checklist manually.

### Task 1: Normalize the active Workshop structure

**Files:**
- Modify: `content/5-Workshop/_index.md`
- Modify: `content/5-Workshop/_index.vi.md`
- Modify: active chapter front matter and links under `content/5-Workshop/`

- [ ] Set unique weights 1–10 for the active chapters and keep the old unrelated draft folders hidden from navigation.
- [ ] Verify the rendered sidebar order is 5.1 → 5.10 and no VPC Endpoint draft is visible.

### Task 2: Write chapters 5.1–5.3

**Files:**
- Modify bilingual pages for `5.1-project-overview`, `5.2-prerequisites`, `5.3-architecture`.

- [ ] Add detailed project purpose, users, flow, Region, architecture diagram placeholder, and evidence checklist.
- [ ] Add precise AWS architecture explanation and screenshot placeholders with captions.
- [ ] Verify all chapter links and image placeholders are valid Markdown/HTML.

### Task 3: Write chapters 5.4–5.6

**Files:**
- Modify bilingual pages for `5.4-backend-rds`, `5.5-cognito-users`, `5.6-frontend-fallback`.

- [ ] Document EC2/API, RDS PostgreSQL, migrations, snapshot safety, Cognito configuration, and the S3/Nginx fallback path.
- [ ] Add screenshot placeholders and exact capture instructions for each chapter.

### Task 4: Write chapters 5.7–5.9

**Files:**
- Modify bilingual pages for `5.7-cicd-oidc`, `5.8-ai-worker`, `5.9-testing-operations`.

- [ ] Document GitHub Actions/OIDC trust, repository variables by name only, SQS/worker/Bedrock job states, CloudWatch/SNS, health checks, and rollback.
- [ ] Add safe evidence checklists and redact-sensitive-data notes.

### Task 5: Write chapter 5.10 and image manifest

**Files:**
- Modify bilingual pages for `5.10-cleanup-lessons`.
- Create: `content/5-Workshop/evidence-checklist.md` only if the site needs a consolidated checklist.

- [ ] Describe cleanup without deleting shared or production resources.
- [ ] Consolidate the screenshot list in capture order, naming each future image file.

### Task 6: Verify and publish

- [ ] Run Hugo build and scan generated pages for missing image references.
- [ ] Confirm bilingual routes and sidebar order.
- [ ] Review `git diff`, commit the Workshop-only changes, and push `main` under the user's worklog publishing rule.

