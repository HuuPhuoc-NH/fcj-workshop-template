---
title: "IAM Roles & S3 Artifact Bucket Setup"
date: 2026-11-29
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

# IAM Roles and S3 Artifact Bucket Setup

The EC2 instance profile gives the running API and worker only the permissions they need. GitHub Actions uses an OIDC provider and separate frontend/backend deployment roles. Trust policies restrict repository, branch, and workflow.

S3 stores frontend releases and backend artifacts. Bucket access should be limited to the deployment role and runtime components that need it. Do not use permanent access keys in workflow files.

> **Image placeholder — `5.9-01-iam-oidc-trust.png`**  
> Capture the trust conditions with account IDs and secrets redacted.

> **Image placeholder — `5.9-02-s3-artifact-bucket.png`**  
> Capture the bucket and artifact list without exposing private files.
