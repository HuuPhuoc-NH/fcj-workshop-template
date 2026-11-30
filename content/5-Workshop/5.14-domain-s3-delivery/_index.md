---
title: "Domain, S3 & Delivery Architecture"
weight: 14
chapter: false
pre: " <b> 5.14. </b> "
---

# Domain, S3 & Delivery Architecture

This evidence consolidates O4 and O5. The project keeps the frontend and backend artifact buckets in S3 and serves the live application from the EC2/Nginx path documented in the current repository.

## Current-state verification

- **S3:** `exam-maker-frontend-cloudmiracle` stores the frontend artifact and `aem-dev-backend-artifacts-9d07a0f131` stores backend release artifacts.
- **HTTPS:** Nginx and Certbot are the current delivery path on EC2; the domain/HTTPS runbook is `docs/aws-o4-domain-https.md`.
- **Architecture note:** the repository records that CloudFront was removed on 27 Nov 2026. The AWS console verification therefore correctly shows no active CloudFront distribution, hosted zone, or ACM certificate in the checked account/region; this page does not claim otherwise.

The S3 bucket list and delivery configuration are retained as evidence from the AWS verification pass. This distinction prevents the Workshop from presenting an earlier CloudFront design as the current deployed state.
