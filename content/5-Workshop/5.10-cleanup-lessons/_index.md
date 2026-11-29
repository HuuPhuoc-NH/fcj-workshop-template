---
draft: true
title: "Cleanup and lessons learned"
date: 2026-11-29
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

# Cleanup and lessons learned

## Cleanup policy

Cleanup must be deliberate because the AWS account contains shared project resources. Before deleting anything, identify its owner, purpose, dependencies, and whether it is needed for the demo or recovery.

Safe review targets include old test artifacts, temporary SSM commands, unused logs, stale alarms, and failed test jobs. Do not delete the shared EC2, RDS database, Cognito User Pool, S3 release bucket, IAM OIDC roles, or snapshots without team approval.

> **Image placeholder — `5.10-01-resource-review.png`**  
> Capture a read-only resource review or list of retained resources. Do not show delete confirmation or execute deletion just for the screenshot.

## Cost and reliability lessons

- A single EC2 and Single-AZ RDS reduce demo cost but do not provide production high availability.
- RDS snapshots are an important safety step before schema changes.
- SQS makes AI processing resilient to slow requests and temporary bursts.
- OIDC is safer than storing long-lived deployment keys.
- A fallback release path keeps the frontend demonstrable when CloudFront is unavailable.
- Logs, metrics, alarms, and job states make failures diagnosable instead of silent.

## Final evidence review

Before submitting the Workshop, check that every chapter has the expected screenshot or an explicitly marked pending placeholder. Check that captions, filenames, and language versions match. Remove accidental secrets from screenshots and commit only the intended AWS worklog changes.

## Evidence checklist

- [ ] Retained resources reviewed.
- [ ] Temporary test artifacts reviewed.
- [ ] Snapshot and rollback evidence preserved where required.
- [ ] All screenshots redacted.
- [ ] Final bilingual pages build successfully.
