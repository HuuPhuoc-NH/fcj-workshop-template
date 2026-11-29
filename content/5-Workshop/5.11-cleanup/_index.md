---
title: "Clean up"
date: 2026-11-29
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

# Clean up

Review temporary artifacts, old test jobs, unused alarms, and logs according to the team's retention decision. Do not delete shared EC2, RDS, Cognito, S3, IAM/OIDC, or snapshot resources without approval.

The final review must confirm that screenshots are redacted, the bilingual pages build, and only the intended AWS worklog files are committed.

> **Image placeholder — `5.11-01-resource-review.png`**  
> Capture a read-only list of retained resources.

## Lessons learned

- Cost-conscious demo choices are different from production high availability.
- Snapshots should precede schema-changing migrations.
- Queue-based AI work keeps the web request responsive.
- OIDC avoids long-lived deployment keys.
- Monitoring and explicit job states make failures easier to investigate.
