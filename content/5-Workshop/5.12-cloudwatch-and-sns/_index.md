---
title: "CloudWatch & SNS Monitoring Setup"
date: 2026-11-29
weight: 12
chapter: false
pre: " <b> 5.12. </b> "
aliases:
  - /5-workshop/5.7-cloudwatch-and-sns/
  - /vi/5-workshop/5.7-cloudwatch-and-sns/
---

In this section, we build a proactive monitoring and alerting stack at **$0/month** (100% within AWS Free Tier): an SNS Topic (`exammaker-dev-alerts`), a 7-day CloudWatch Log Group (`/exammaker/dev/app`) with 4 Metric Filters, and exactly **10/10 Standard CloudWatch Alarms**.

---

## 1. Create SNS Topic & Email Subscription

### Step 1: Create the `exammaker-dev-alerts` SNS Topic

1. Open **Amazon SNS** in `ap-southeast-1` → select **Topics** → **Create topic**.
2. Configure:
   - **Type:** Standard
   - **Name:** `exammaker-dev-alerts`
   - **Display name:** `ExamMakerAlert` (maximum message size: 256 KiB)
3. Click **Create topic**.

<img src="/fcj-workshop-template/images/5-Workshop/5.7-cloudwatch-and-sns/13.png" alt="Create Amazon SNS topic exammaker-dev-alerts">

### Step 2: Subscribe Operations Team Emails

1. Inside the `exammaker-dev-alerts` topic, click **Create subscription**.
2. Select **Protocol: Email** and enter the engineering team email addresses (4 subscribers).
3. Click **Confirm subscription** in each confirmation email so every subscription becomes **Confirmed**.

<img src="/fcj-workshop-template/images/5-Workshop/5.7-cloudwatch-and-sns/13.2.png" alt="Subscribe operations team emails to the SNS topic">

## 2. Create 7-Day Log Group & Metric Filters

### Step 1: Create `/exammaker/dev/app` Log Group with 7-Day Retention

1. Open **Amazon CloudWatch** → **Logs** → **Log groups** → **Create log group**.
2. Configure:
   - **Log group name:** `/exammaker/dev/app`
   - **Retention setting:** `1 week (7 days)`
   - **Log class:** Standard

The 7-day retention keeps log storage comfortably below the 5 GB free-tier limit.

<img src="/fcj-workshop-template/images/5-Workshop/5.7-cloudwatch-and-sns/14.png" alt="Create CloudWatch log group /exammaker/dev/app with 7-day retention">

### Step 2: Create 4 Metric Filters Under Namespace `ExamMaker/Dev`

Inside `/exammaker/dev/app`, open **Metric filters** → **Create metric filter** to publish four operational metrics into namespace `ExamMaker/Dev` (`Metric value = 1`, `Unit = Count`):

1. `Api5xxCount` — tracks HTTP 5xx server errors from the backend API.
2. `WorkerHeartbeat` — verifies that the background AI Worker process is alive.
3. `StuckRunningJobs` — detects jobs stuck in the `Running` state.
4. `WorkerErrorCount` — counts unhandled Worker exceptions during Bedrock/RDS calls.

<img src="/fcj-workshop-template/images/5-Workshop/5.7-cloudwatch-and-sns/14.2.png" alt="Create CloudWatch metric filter in namespace ExamMaker/Dev">

## 3. Configure & Verify 10 CloudWatch Alarms

### Complete Set of 10/10 Standard CloudWatch Alarms (`Period = 300s` — Free Tier $0)

All 10 alarms route notifications to the `exammaker-dev-alerts` SNS Topic and report **100% OK** status:

1. `exammaker-dev-worker-heartbeat`: `< 1` over 5 minutes.
2. `exammaker-dev-worker-errors`: `>= 3` errors over 5 minutes.
3. `exammaker-dev-api-5xx`: `>= 5` HTTP 5xx responses over 5 minutes.
4. `exammaker-dev-ebs-stalled-io`: `> 0` stalled I/O events on the root EBS volume.
5. `exammaker-dev-worker-stuck-jobs`: `> 0` stuck jobs over 5 minutes.
6. `exammaker-dev-rds-connections-high`: `> 50` database connections.
7. `exammaker-dev-sqs-dlq-depth`: `> 0` messages in the Dead-Letter Queue.
8. `exammaker-dev-sqs-oldest-msg`: oldest message age `> 600s` (10 minutes).
9. `exammaker-dev-ec2-cpu-high`: CPU utilization `> 80%` for 10 minutes (2 × 5m).
10. `exammaker-dev-rds-storage-low`: free storage space `< 2 GB` (2,147,483,648 bytes).

<img src="/fcj-workshop-template/images/5-Workshop/5.7-cloudwatch-and-sns/15.png" alt="Verify all 10 CloudWatch alarms in OK state">

## 4. Verification via AWS CLI

```bash
# Run the automated verification script for SNS, Log Group, 4 Metric Filters & 10 Alarms
./infra/cloudwatch/verify-cloudwatch.sh

# Or inspect all 10 CloudWatch Alarms directly
aws cloudwatch describe-alarms \
  --alarm-name-prefix exammaker-dev- \
  --region ap-southeast-1 \
  --query 'MetricAlarms[*].{Name:AlarmName,State:StateValue}' \
  --output table
```

> **Tip — $/Month Operational Excellence (Free Tier Optimization):**
>
> - Enforcing **7-day log retention** on `/exammaker/dev/app` keeps log storage below the 5 GB free-tier limit.
> - Provisioning exactly **10/10 Standard Alarms** (`Period = 300s`) maximizes the 10 free AWS CloudWatch Alarms while covering application health (API 5xx, Worker Heartbeat, Stuck Jobs) and infrastructure metrics (EC2 CPU, EBS I/O, RDS, SQS DLQ).
