---
title: "CloudWatch & SNS Monitoring Setup"
date: 2026-11-29
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

# CloudWatch and SNS Monitoring Setup

CloudWatch collects API logs, worker logs, application metrics, queue signals, and instance-health information. Useful alarms include worker heartbeat, failed requests, queue depth, and infrastructure health.

SNS can notify the team when an alarm enters the ALARM state. The notification screenshot must hide email addresses, account IDs, and full resource identifiers.

> **Image placeholder — `5.7-01-cloudwatch-log-group.png`**  
> Capture the relevant log group or recent event.

> **Image placeholder — `5.7-02-cloudwatch-sns-alarm.png`**  
> Capture alarm status and notification configuration safely.
