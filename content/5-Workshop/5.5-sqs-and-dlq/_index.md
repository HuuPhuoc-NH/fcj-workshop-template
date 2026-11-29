---
title: "Amazon SQS & DLQ Setup"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

# Amazon SQS and DLQ Setup

The API places long-running AI generation requests on SQS. The EC2 worker receives a message, calls Bedrock, stores draft questions in RDS, and updates the job state.

The normal lifecycle is `Queued` → `Running` → `Succeeded`. Failed processing is retried, and messages that exceed the retry limit are routed to a dead-letter queue. The message is deleted only after successful processing.

> **Image placeholder — `5.5-01-sqs-dlq.png`**  
> Capture queue names and useful metrics without exposing message bodies.

> **Image placeholder — `5.5-02-job-completed.png`**  
> Capture a non-sensitive test job completing.
