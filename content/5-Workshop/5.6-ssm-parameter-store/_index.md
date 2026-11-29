---
title: "SSM Parameter Store Configuration"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# SSM Parameter Store Configuration

Parameter Store keeps environment-specific runtime configuration outside the repository. Typical values include database settings, queue URLs, service endpoints, and deployment parameters. Sensitive values must use an encrypted secret mechanism and must not be displayed in screenshots.

Systems Manager also provides the controlled path for sending deployment commands to EC2. A frontend fallback release can be downloaded from S3, extracted into a new directory, linked as `current`, and served through Nginx.

> **Image placeholder — `5.6-01-parameters.png`**  
> Capture parameter names only; hide values.

> **Image placeholder — `5.6-02-ssm-command.png`**  
> Capture a successful SSM command with sensitive output cropped.
