---
title: "Domain, S3 & Delivery Architecture"
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
aliases:
  - /5-workshop/5.13-domain-s3-delivery/
  - /vi/5-workshop/5.13-domain-s3-delivery/
---

This section consolidates O4 and O5: the HTTPS domain path and the S3-based artifact/delivery design. The current repository records an architecture change, so the page distinguishes the original CloudFront plan from the active EC2/Nginx delivery path.

This page separates the original delivery design from the current deployed state. That distinction matters because the repository documentation records an architecture change: CloudFront was removed and Nginx on EC2 became the active delivery path.

## Current-state verification

| Area | Expected result | Evidence or source |
| --- | --- | --- |
| Artifact storage | Frontend and backend release artifacts are kept in S3 | S3 bucket inventory |
| HTTPS entry point | Nginx/Certbot serves the active EC2 endpoint | `docs/aws-o4-domain-https.md` |
| Security | Buckets remain private and access is role-based | IAM/S3 configuration |
| Architecture record | CloudFront is documented as removed from the active deployment | Repository runbook |

### Step 1: Verify the artifact stores

- **S3:** `exam-maker-frontend-cloudmiracle` stores the frontend artifact and `aem-dev-backend-artifacts-9d07a0f131` stores backend release artifacts.

The frontend bucket contains the static release output, while the backend bucket keeps deployable release artifacts for repeatable deployment and rollback. Keep both buckets private and access them through the project IAM roles.

![Project S3 buckets](/fcj-workshop-template/images/5.13_1-s3-buckets.png)

*Figure 5.13-1. AWS S3 bucket inventory showing the frontend and backend artifact stores.*

### Step 2: Verify the HTTPS delivery host

The active HTTPS path is Nginx and Certbot on EC2; the domain/HTTPS runbook is `docs/aws-o4-domain-https.md`. Check that the domain resolves to the instance Elastic IP, Nginx listens on ports 80/443, HTTP redirects to HTTPS, and the certificate renewal hook is installed.

The EC2 instance is the current origin. Nginx terminates HTTPS and forwards `/api` traffic to the backend service while serving the frontend build. The certificate renewal hook is maintained with the deployment configuration.

![Delivery host evidence](/fcj-workshop-template/images/5.12_2-ec2-instance-overview.png)

*Figure 5.13-2. The EC2 delivery host used by the current architecture.*

The EC2 screenshot is supporting infrastructure evidence; the domain, certificate, Nginx headers, and renewal behavior are documented in the runbook rather than claimed by this image alone.

### Step 3: Record the CloudFront design decision
- **Architecture note:** the repository records that CloudFront was removed on 27 Nov 2026. The AWS console verification therefore correctly shows no active CloudFront distribution, hosted zone, or ACM certificate in the checked account/region; this page does not claim otherwise.

The S3 bucket list and delivery configuration are retained as evidence from the AWS verification pass. This distinction prevents the Workshop from presenting an earlier CloudFront design as the current deployed state.

## Verification checklist

1. Frontend and backend artifacts are stored in the named S3 buckets.
2. Nginx/Certbot is the active HTTPS path on the EC2 host.
3. CloudFront, ACM, and Route 53 are not described as active resources when the console shows none.
4. The active HTTPS claims are supported by the domain/Nginx runbook, not by the S3 screenshot alone.
