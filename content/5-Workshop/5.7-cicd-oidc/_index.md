---
draft: true
title: "CI/CD and GitHub OIDC"
date: 2026-11-29
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

# CI/CD and GitHub OIDC

## Deployment workflow

GitHub Actions builds, checks, packages, and deploys the application. Frontend and backend deployments are separate so each workflow can be reviewed and retried independently. A successful workflow should leave an identifiable artifact and a traceable deployment result.

## OIDC trust model

GitHub's OIDC token lets a workflow assume an AWS IAM role without storing a long-lived access key. The trust policy must restrict the subject to this repository, the `main` branch, and the expected workflow name. The frontend and backend roles should remain separate.

> **Image placeholder — `5.7-01-github-actions-success.png`**  
> Capture a successful `Deploy frontend` or `Deploy backend` run. Hide secret values in logs.

> **Image placeholder — `5.7-02-oidc-trust-policy.png`**  
> Capture the OIDC provider and trust-policy conditions. Redact the AWS account ID if required.

## Repository variables

Non-sensitive variables may include the frontend bucket name, backend artifact bucket, Cognito domain, Cognito client ID, public URL, and EC2 instance ID. Variable names must match the workflow exactly. Secret values should not be shown in the report.

## Least privilege

The frontend role should only access the frontend release path and the actions needed by the frontend workflow. The backend role should only access backend artifacts, SSM deployment actions, and the resources required by the backend workflow. This separation limits the effect of a workflow mistake.

## Evidence checklist

- [ ] Successful workflow run.
- [ ] OIDC provider configured.
- [ ] Frontend and backend trust policies restricted to the correct repo/branch/workflow.
- [ ] Repository variable names visible without values that are sensitive.
- [ ] No access key or token appears in the screenshot.
