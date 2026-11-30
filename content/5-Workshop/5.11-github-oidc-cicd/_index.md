---
title: "GitHub OIDC & CI/CD Evidence"
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
aliases:
  - /5-workshop/5.14-github-oidc-cicd/
  - /vi/5-workshop/5.14-github-oidc-cicd/
---

This section documents O6 and O7. GitHub Actions authenticates to AWS through OIDC, while separate backend and frontend deploy roles keep permissions scoped to the project.

The goal is to remove static AWS access keys from CI/CD. Each workflow obtains short-lived credentials from GitHub's OIDC token and assumes only the role required for that deployment.

| Control | What to verify | Evidence |
| --- | --- | --- |
| Identity federation | GitHub OIDC provider exists | IAM identity-provider screenshot |
| Least privilege | Backend and frontend roles are separate and repository-scoped | IAM roles and trust policy |
| Delivery | Workflows complete on `main` | GitHub Actions history |
| Recovery | Previous frontend artifact remains available | Deployment workflow/runbook |

## Step 1: Verify the OIDC trust foundation

Open **IAM → Identity providers** and confirm `token.actions.githubusercontent.com`. Then open **IAM → Roles** and filter by `aem-`. The backend and frontend deploy roles should show GitHub OIDC as their trusted entity, with trust conditions restricted to the project repository and `main` branch.

![GitHub OIDC provider](/fcj-workshop-template/images/5.14_1-oidc-provider.png)

*Figure 5.14-1. IAM identity providers page showing the GitHub Actions OIDC provider.*

## Step 2: Verify the deploy roles

Confirm the roles `aem-github-backend-deploy-role` and `aem-github-frontend-deploy-role`. The backend role needs only the permissions required to publish the backend release and trigger the documented deployment path; the frontend role needs the S3 delivery permissions and the configured frontend deployment actions.

![GitHub deployment roles](/fcj-workshop-template/images/5.14_2-iam-roles.png)

*Figure 5.14-2. IAM roles filtered by the project prefix, including both deploy roles.*

## Step 3: Verify the deployment workflows

Open the repository **Actions** tab and inspect the latest runs for CI, backend deployment, and frontend deployment. A successful backend run publishes the release to the EC2 runtime; a successful frontend run syncs the static build to S3. Review the workflow log when a run fails instead of treating the green summary alone as proof of artifact contents.

![GitHub Actions workflow history](/fcj-workshop-template/images/5.14_3-actions-runs.png)

*Figure 5.14-3. GitHub Actions workflow history used to verify CI/CD execution.*

## Step 4: Verify rollback readiness

Confirm that the frontend workflow preserves the previous release artifact instead of deleting every older object. A rollback can then restore the last known-good object before a new deployment is attempted.

The implementation references are `docs/aws-o6-github-oidc.md`, `docs/aws-o7-frontend-cicd.md`, and `infra/deploy/`. The current pipeline does not claim a CloudFront invalidation step because CloudFront was removed from the active architecture.

{{% notice tip %}}
The evidence proves both identity and delivery: OIDC removes long-lived keys, trust policies restrict who can assume the roles, and Actions history proves the workflows completed.
{{% /notice %}}
