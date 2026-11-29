---
draft: true
title: "Testing, observability, and rollback"
date: 2026-11-29
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

# Testing, observability, and rollback

## Application checks

Verify the public frontend, a static asset, Cognito sign-in, an authenticated API request, and the health endpoint. Test the AI flow with non-sensitive data and confirm the job status is visible to the frontend.

> **Image placeholder — `5.9-01-health-and-auth-check.png`**  
> Capture successful health and authenticated checks without showing access tokens.

## CloudWatch and SNS

CloudWatch logs should make it possible to distinguish API errors, worker errors, queue delays, and database connectivity problems. Metrics and alarms should focus on useful signals such as instance health, worker heartbeat, queue depth, and failed requests. SNS can notify the team when an alarm enters the ALARM state.

> **Image placeholder — `5.9-02-cloudwatch-alarm.png`**  
> Capture an alarm or metric status. Crop out email addresses and sensitive identifiers.

## Deployment verification

After a release, check the workflow result, artifact, application version, frontend asset, login, API health, and one representative business operation. Record the time and commit or release identifier so the result is traceable.

## Rollback

The fallback frontend keeps the previous release directory. If the new release is unhealthy, point `current` back to the previous release and reload Nginx. For a backend or schema issue, stop further rollout, preserve logs, and use the pre-deployment RDS snapshot according to the team's recovery decision.

Do not claim a rollback is tested unless a safe test has actually been performed. A screenshot may document the available release list without changing production state.

## Evidence checklist

- [ ] Green GitHub check.
- [ ] Frontend and static asset load.
- [ ] Cognito and authenticated API check.
- [ ] CloudWatch log/metric/alarm.
- [ ] Release list or rollback evidence if safely tested.
