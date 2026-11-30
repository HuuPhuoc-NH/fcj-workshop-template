---
title: "GitHub OIDC & CI/CD Evidence"
weight: 15
chapter: false
pre: " <b> 5.15. </b> "
---

# GitHub OIDC & CI/CD Evidence

This section documents O6 and O7. GitHub Actions authenticates to AWS through the OIDC provider, while separate deploy roles keep backend and frontend permissions scoped to the project.

- **OIDC provider:** `token.actions.githubusercontent.com` is configured as an OpenID Connect identity provider.
- **Deploy roles:** `aem-github-backend-deploy-role` and `aem-github-frontend-deploy-role` trust GitHub OIDC and are restricted to the project repository/main-branch subject.
- **CI/CD result:** the GitHub Actions history shows successful CI, backend deployment, and frontend deployment runs on `main`.
- **Rollback:** the frontend workflow preserves the previous S3 artifact so a prior release can be restored without long-lived AWS access keys.

The implementation references are `docs/aws-o6-github-oidc.md`, `docs/aws-o7-frontend-cicd.md`, and `infra/deploy/`. The current pipeline no longer claims a CloudFront invalidation step because CloudFront was removed from the active architecture.
