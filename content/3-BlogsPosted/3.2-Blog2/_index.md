---
title: "Blog 2: CloudFront Fallback with S3, SSM & EC2"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
aliases:
  - /3-blogs-posted/3.2-blog3/
---

CloudFront is often used to deliver static frontends quickly and reliably. In a new environment, however, a distribution may be delayed by access permissions, DNS and HTTPS setup, account limits, or the need to test an application quickly. An alternative deployment path is:

**GitHub Actions → Amazon S3 → AWS Systems Manager → Amazon EC2 → Nginx → users**

S3 stores versioned release packages. EC2 downloads the selected package and serves the website through Nginx; S3 is not the user-facing website endpoint.

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog3-fallback-architecture.png" alt="CloudFront fallback architecture with GitHub Actions, Amazon S3, Systems Manager, EC2, and Nginx" style="width: 100%; max-width: 1200px; height: auto;">
<figcaption>Figure 1: Build, artifact storage, and frontend deployment through S3, Systems Manager, and EC2. HTTPS must be configured at the user-facing entry point.</figcaption>
</figure>

## 1. Why Have a Fallback?

CloudFront provides edge caching that reduces latency and origin load. Its adoption can nevertheless be delayed when:

- The team cannot yet create or update a distribution.
- DNS or the HTTPS certificate is not ready.
- Access between CloudFront and the S3 origin has not been configured.
- A quick test is needed within the current budget or account limits.

EC2 and Nginx can provide an interim route. The frontend can still be built automatically, served over HTTPS once the certificate is configured, and rolled back if a new release fails.

## 2. What Each Component Does

| Component | Responsibility |
|---|---|
| GitHub Actions | Builds the frontend and creates a release package. |
| Amazon S3 | Stores each release artifact in a private bucket. |
| GitHub OIDC & IAM | Grants the workflow temporary AWS credentials instead of a long-lived access key. |
| AWS Systems Manager Run Command | Sends deployment commands to EC2 without opening SSH to GitHub Actions. |
| EC2 & IAM instance profile | Downloads, verifies, extracts, and activates the release. |
| Nginx | Serves the active release's HTML, CSS, and JavaScript. |
| The `current` symlink | Points to the release being served. |

End users do not need access to the S3 bucket. EC2 needs read access only to the relevant artifact prefix. If the instance is in a private subnet, users still need an appropriate public entry point, such as a load balancer or reverse proxy. Systems Manager handles the management and deployment path, not public website access.

## 3. Frontend Deployment Flow

- **Step 1 — Build:** GitHub Actions installs dependencies and runs the build to produce a static output directory, such as `out/`.
- **Step 2 — Package:** Archive the output as `frontend.tar.gz` and create `frontend.tar.gz.sha256`. The checksum lets EC2 detect an incomplete or changed download.
- **Step 3 — Upload to S3:** Store both files under a unique release ID combining the commit SHA, GitHub Run ID, and Run Attempt so reruns never overwrite earlier releases:

```text
frontend/releases/<release-id>/frontend.tar.gz
frontend/releases/<release-id>/frontend.tar.gz.sha256
```

- **Step 4 — Call Systems Manager:** The workflow obtains temporary permissions through GitHub OIDC, then uses Run Command to target the intended EC2 instance without static AWS access keys or an open SSH port.
- **Step 5 — Activate on EC2:** The deployment script downloads both files, runs `sha256sum -c`, extracts the archive into a new release directory, grants Nginx read permissions, creates `current.next`, atomically switches the `current` symlink, validates and reloads Nginx, and verifies the home page plus a `_next/` static asset.

## 4. Why Use the `current` Symlink?

Extracting directly over the directory currently served can expose an incomplete frontend during deployment. Keep each version in its own directory instead:

```text
releases/release-1/
releases/release-2/
releases/release-3/
current -> releases/release-3/
```

Nginx always serves from `current`. Switch the symlink only after the new release has been downloaded, checked, and prepared. If the post-switch check fails, point `current` back to the previous release, reload Nginx, and test again. Never delete the release currently targeted by `current`.

## 5. Managing EC2 with Systems Manager & Securing with GitHub OIDC

- **Systems Manager:** Sends commands to EC2 without an SSH key or inbound port 22. The instance needs a running SSM Agent, a suitable IAM instance profile, and outbound HTTPS connectivity to Systems Manager and S3 endpoints; confirm that the instance is **Online** in Systems Manager.
- **GitHub OIDC:** Grants temporary AWS credentials scoped strictly to the target repository, branch/environment, S3 release prefix, and SSM target—eliminating long-lived AWS access keys in GitHub Secrets.

## 6. Common Failures & Rollback

| Symptom | What to check |
|---|---|
| CSS or JavaScript returns 404 | Whether `_next/` and other assets are in the artifact, Nginx points to `current`, and Nginx can read the files. |
| Checksum mismatch | Whether the `.sha256` filename, archive, and release ID come from the same build. |
| Run Command cannot reach EC2 | The instance's **Online** status, SSM Agent, instance profile, and endpoint connectivity. |
| `AssumeRoleWithWebIdentity` fails | OIDC audience, repository, branch or environment, and IAM trust-policy conditions. |

**Rollback strategy:** If deployment fails before the symlink switch, leave the existing website untouched. If it fails after the switch, point `current` back to the previous release, reload Nginx, and retest the home page and a static asset.

## 7. Trade-offs & Pre-deployment Checklist

- **Trade-offs vs. CloudFront:** The fallback is easy to inspect on EC2, requires no CloudFront distribution, supports automated deployment and explicit rollback without SSH. In return, EC2 must stay running, the team manages Nginx/HTTPS/logs, and there is no global edge caching. Treat this as an interim fallback until CloudFront is added on top of the same S3 release pipeline.
- **Pre-deployment checklist:**
  - S3 bucket is private; EC2 can read only the required artifact prefix.
  - GitHub OIDC role is scoped to the exact repository and branch/environment.
  - EC2 appears **Online** in Systems Manager and Nginx can read `current`.
  - Archive and checksum share the same unique release ID.
  - Post-deploy smoke test checks the home page and at least one static asset, and rollback has been tested.
  - User-facing HTTPS is configured and verified.

## Conclusion

When CloudFront is unavailable, S3, GitHub OIDC, Systems Manager, EC2, and Nginx provide a controlled, auditable frontend deployment path with checksum verification and atomic symlink rollback.

## References & Community Post

- **AWS Docs:** [Uploading objects to Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html)
- **AWS Docs:** [AWS Systems Manager Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/execute-remote-commands.html)
- **AWS Docs:** [Configure instance permissions for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-instance-permissions.html)
- **AWS Docs:** [Create VPC endpoints for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)
- **GitHub Docs:** [Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- **Community Post Proof:** [AWS Study Group - First Cloud Journey](https://www.facebook.com/groups/awsstudygroupfcj)
