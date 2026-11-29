---
draft: true
title: "AI worker and asynchronous processing"
date: 2026-11-29
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

# AI worker and asynchronous processing

## Why a queue is needed

Generating questions through an AI model can take longer than a normal API request. The API therefore records a job and places a message on SQS instead of waiting for Bedrock inside the user's request.

## Job lifecycle

The application should expose a clear lifecycle:

`Queued` → `Running` → `Succeeded`

If processing fails, the job becomes `Failed` and the message can be retried according to the worker policy. A dead-letter queue is used when a message exceeds its retry limit.

> **Image placeholder — `5.8-01-sqs-queue-dlq.png`**  
> Capture the main queue and DLQ names with useful metrics. Do not reveal message bodies containing user data.

## Worker steps

1. Receive a message from SQS.
2. Validate the job identifier and parameters.
3. Update the job state to `Running`.
4. Call the approved Amazon Bedrock model.
5. Validate and normalize the response.
6. Store draft questions and metadata in RDS.
7. Set the job to `Succeeded`, or record the error and set `Failed`.
8. Delete the message only after successful processing.

The worker must be idempotent enough to handle a retry safely. It should not create duplicate final data merely because a message is delivered again.

> **Image placeholder — `5.8-02-worker-running.png`**  
> Capture the worker service/process running on EC2 or its operational log with sensitive data removed.

> **Image placeholder — `5.8-03-ai-job-completed.png`**  
> Capture a test job moving from queued/running to completed. Use non-sensitive test content.

## Evidence checklist

- [ ] Main SQS queue.
- [ ] DLQ or retry configuration.
- [ ] Worker running.
- [ ] Job completion and stored result.
- [ ] No message body, prompt containing personal data, credential, or token exposed.
