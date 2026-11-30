---
title: "Amazon SQS & DLQ Setup"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
aliases:
  - /5-workshop/5.5-sqs-and-dlq/
  - /vi/5-workshop/5.5-sqs-and-dlq/
---

In this section, we set up asynchronous processing with **Amazon SQS** for AI question generation and validation jobs (15–45 seconds per job), consisting of a **Dead-Letter Queue** (`exammaker-dev-ai-jobs-dlq`) and a **Main Queue** (`exammaker-dev-ai-jobs`) configured with a **300-second visibility timeout**, **20-second Long Polling**, and a **Redrive Policy** (`maxReceiveCount = 3`).

---

## 1. Create Dead-Letter Queue (DLQ)

### Create the Dead-Letter Queue (`exammaker-dev-ai-jobs-dlq`) First

1. Open **Amazon SQS** in `ap-southeast-1` → click **Create queue**.
2. Configure the queue parameters:

   - **Type:** `Standard`
   - **Name:** `exammaker-dev-ai-jobs-dlq`
   - **Visibility timeout:** `30` Seconds
   - **Message retention period:** `14` Days (retains failed job payloads long enough for engineering root-cause analysis)
   - **Delivery delay:** `0` Seconds
   - **Maximum message size:** `256` KiB
   - **Receive message wait time:** `0` Seconds
   - **Encryption:** `Enabled` — `Amazon SQS key (SSE-SQS)` ($0).

<img src="/fcj-workshop-template/images/5-Workshop/5.5-sqs-and-dlq/sample-8.png" alt="Create Dead-Letter Queue">

3. Click **Create queue**.

---

## 2. Create Main Queue

### Create the Main Queue (`exammaker-dev-ai-jobs`) with Long Polling & Redrive Policy

1. In **Amazon SQS**, click **Create queue**.
2. Configure optimal settings for the Amazon Bedrock AI Worker:

   - **Type:** `Standard`
   - **Name:** `exammaker-dev-ai-jobs`
   - **Visibility timeout:** `300` Seconds (5 minutes) — safely exceeds the maximum Worker execution duration so SQS does not redeliver an in-progress job.
   - **Message retention period:** `4` Days
   - **Delivery delay:** `0` Seconds
   - **Maximum message size:** `256` KiB
   - **Receive message wait time (Long Polling):** `20` Seconds — eliminates approximately 99% of empty polling requests, staying within the 1 million free requests/month tier.
   - **Encryption:** `Amazon SQS key (SSE-SQS)` ($0).
   - **Dead-letter queue (Redrive policy):** attach `exammaker-dev-ai-jobs-dlq` with **Maximum receives = `3`**.

<img src="/fcj-workshop-template/images/5-Workshop/5.5-sqs-and-dlq/sample-9.png" alt="Create Main Queue">

3. Click **Create queue**.

---

## 3. Verify 2 SQS Queues

### Confirm Queues (2) Are Provisioned and Clean

Inspect the **Amazon SQS** → **Queues** overview to confirm both queues (`exammaker-dev-ai-jobs` and `exammaker-dev-ai-jobs-dlq`) are created and clean (`Messages available = 0`, `Messages in flight = 0`).

<img src="/fcj-workshop-template/images/5-Workshop/5.5-sqs-and-dlq/sample-10.png" alt="Verify both SQS queues are active and clean">

---

## 4. Verification via AWS CLI

```bash
# Run the automated SQS & DLQ verification script
./infra/sqs/verify-sqs.sh

# Or list project queues directly via AWS CLI
aws sqs list-queues --queue-name-prefix exammaker-dev --region ap-southeast-1
```

> **Tip — Reliability & Cost Pillar Rationale**
>
> - **Visibility timeout = 300s** safely exceeds the Amazon Bedrock job duration (15–45s), preventing duplicate concurrent execution of the same AI job.
> - **Long Polling (`ReceiveMessageWaitTimeSeconds = 20`)** cuts empty polling requests by approximately 99%, keeping SQS well inside the **1 million free requests/month** tier.

