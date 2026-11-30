---
title: "Domain, S3 & Delivery Architecture"
weight: 14
chapter: false
pre: " <b> 5.14. </b> "
---

This evidence consolidates O4 and O5. The project keeps the frontend and backend artifact buckets in S3 and serves the live application from the EC2/Nginx path documented in the current repository.

This page separates the original delivery design from the current deployed state. That distinction matters because the repository documentation records an architecture change: CloudFront was removed and Nginx on EC2 became the active delivery path.

## Current-state verification

### Step 1: Verify the artifact stores

- **S3:** `exam-maker-frontend-cloudmiracle` stores the frontend artifact and `aem-dev-backend-artifacts-9d07a0f131` stores backend release artifacts.

The frontend bucket contains the static release output, while the backend bucket keeps deployable release artifacts for repeatable deployment and rollback. Keep both buckets private and access them through the project IAM roles.

![Project S3 buckets](/fcj-workshop-template/images/5.14_1-s3-buckets.png)

*Figure 5.14-1. AWS S3 bucket inventory showing the frontend and backend artifact stores.*

### Step 2: Verify the HTTPS delivery host
- **HTTPS:** Nginx and Certbot are the current delivery path on EC2; the domain/HTTPS runbook is `docs/aws-o4-domain-https.md`.

The EC2 instance is the current origin. Nginx terminates HTTPS and forwards `/api` traffic to the backend service while serving the frontend build. The certificate renewal hook is maintained with the deployment configuration.

![Delivery host evidence](/fcj-workshop-template/images/5.13_2-ec2-instance-overview.png)

*Figure 5.14-2. The EC2 delivery host used by the current architecture.*

### Step 3: Record the CloudFront design decision
- **Architecture note:** the repository records that CloudFront was removed on 27 Nov 2026. The AWS console verification therefore correctly shows no active CloudFront distribution, hosted zone, or ACM certificate in the checked account/region; this page does not claim otherwise.

The S3 bucket list and delivery configuration are retained as evidence from the AWS verification pass. This distinction prevents the Workshop from presenting an earlier CloudFront design as the current deployed state.

## Verification checklist

1. Frontend and backend artifacts are stored in the named S3 buckets.
2. Nginx/Certbot is the active HTTPS path on the EC2 host.
3. CloudFront, ACM, and Route 53 are not described as active resources when the console shows none.
