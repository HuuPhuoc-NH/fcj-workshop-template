---
draft: true
title: "Frontend and CloudFront fallback"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# Frontend delivery and fallback deployment

## Preferred delivery path

The frontend is built as static files and uploaded to an S3 release bucket. When CloudFront is available for the working domain, it serves those files as the public distribution layer. The release must contain the application assets and the configuration required by the browser client.

## Current fallback path

When CloudFront is not available for the current deployment path, GitHub Actions packages a release and uploads it to S3. Systems Manager sends a command to EC2. The command downloads the artifact, extracts it into a new release directory, updates the `current` symlink, and reloads Nginx.

Keeping releases in separate directories makes rollback possible: the previous release remains available while the new release is verified.

> **Image placeholder — `5.6-01-frontend-s3-release.png`**  
> Capture the S3 release artifact name and upload time. Do not show credentials or private configuration files.

> **Image placeholder — `5.6-02-ssm-deploy-command.png`**  
> Capture a successful SSM command with command output cropped to the deployment result.

> **Image placeholder — `5.6-03-frontend-running.png`**  
> Capture the deployed frontend and a fingerprinted asset loading successfully.

## Release verification

After deployment, verify that the browser loads the expected version, static assets return successfully, Cognito login still works, and the API base URL points to the intended environment. If the release is unhealthy, switch `current` back to the previous release and reload Nginx.

## Evidence checklist

- [ ] S3 artifact exists.
- [ ] SSM command succeeded.
- [ ] Frontend loads from the deployed path.
- [ ] Previous release remains available for rollback.
- [ ] No screenshot contains an environment secret or token.
