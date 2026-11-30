---
title: "GitHub OIDC & CI/CD Evidence"
weight: 15
chapter: false
pre: " <b> 5.15. </b> "
---

This section documents O6 and O7. GitHub Actions authenticates to AWS through the OIDC provider, while separate deploy roles keep backend and frontend permissions scoped to the project.

The purpose of this setup is to remove static AWS access keys from CI/CD. Each workflow obtains short-lived credentials through GitHub's OIDC token and assumes only the role required for that deployment.

## Step 1: Verify the OIDC trust foundation

- **OIDC provider:** `token.actions.githubusercontent.com` is configured as an OpenID Connect identity provider.
- **Deploy roles:** `aem-github-backend-deploy-role` and `aem-github-frontend-deploy-role` trust GitHub OIDC and are restricted to the project repository/main-branch subject.
- **CI/CD result:** the GitHub Actions history shows successful CI, backend deployment, and frontend deployment runs on `main`.
- **Rollback:** the frontend workflow preserves the previous S3 artifact so a prior release can be restored without long-lived AWS access keys.

Open **IAM → Identity providers** to confirm the provider, then open **IAM → Roles** and filter by `aem-`. The two GitHub deploy roles should show the GitHub OIDC provider as their trusted entity. Their trust policies must restrict the repository and the `main` branch.

![GitHub OIDC provider](/fcj-workshop-template/images/5.15_1-oidc-provider.png)

*Figure 5.15-1. IAM identity providers page showing the GitHub Actions OIDC provider.*

![GitHub deployment roles](/fcj-workshop-template/images/5.15_2-iam-roles.png)

*Figure 5.15-2. IAM roles filtered by the project prefix, including the backend and frontend deploy roles.*

![Repository and infrastructure evidence](/fcj-workshop-template/images/5.12_7-github-docs.png)

*Figure 5.15-3. Repository documentation and infrastructure layout supporting the deployment roles.*

## Step 2: Verify the deployment workflows

Open the repository **Actions** tab and check the latest runs for `CI`, `Deploy backend`, and `Deploy frontend`. A successful backend run publishes the release to the EC2 runtime; a successful frontend run syncs the static artifact to S3. The workflow keeps the previous artifact available for rollback.

The implementation references are `docs/aws-o6-github-oidc.md`, `docs/aws-o7-frontend-cicd.md`, and `infra/deploy/`. The current pipeline no longer claims a CloudFront invalidation step because CloudFront was removed from the active architecture.

![GitHub Actions workflow history](/fcj-workshop-template/images/5.15_3-actions-runs.png)

*Figure 5.15-4. GitHub Actions workflow history used to verify CI/CD execution.*

{{% notice tip %}}
The evidence proves both identity and delivery: OIDC removes long-lived keys, the trust policy limits who can assume the roles, and the Actions history proves the workflows completed.
{{% /notice %}}
