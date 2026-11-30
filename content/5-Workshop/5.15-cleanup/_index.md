---
title: "Clean Up"
date: 2026-11-29
weight: 15
chapter: false
pre: " <b> 5.15. </b> "
aliases:
  - /5-workshop/5.16-cleanup/
  - /vi/5-workshop/5.16-cleanup/
---

This guide covers the complete teardown procedure for all **AI Exam Maker** infrastructure resources in the **`ap-southeast-1` (Singapore)** region after completing the demo and project evaluation, ensuring zero unexpected background charges.

{{% notice info %}}
**Operational Note (if only pausing overnight before the demo day):** When you only choose **Stop temporarily** on **Amazon RDS (`exammaker-dev-pg`)**, AWS keeps the stopped state for a maximum of **7 days** and automatically restarts the database after 7 days, resuming hourly billing. Once the workshop/demo is finished, execute the **complete Cleanup procedure** below in dependency order.
{{% /notice %}}

---

## Step 1: Empty and Delete Storage S3 Buckets

Amazon S3 does not allow deleting a non-empty bucket directly, so each bucket must be emptied (`Empty`) before deletion (`Delete`):

1. Open **Amazon S3** → select **General purpose buckets** in the left navigation.
2. Select the two project buckets in `ap-southeast-1` one by one: **`exam-maker-frontend-cloudmiracle`** (static frontend) and **`aem-dev-backend-artifacts-9d07a0f131`** (backend release artifacts).
3. Click **Empty** → enter `permanently delete` to remove all objects and versions inside.
4. Return to the bucket list, select the bucket again, and click **Delete** to permanently remove it.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/01-s3-empty-delete.png" alt="Empty and delete S3 buckets">

## Step 2: Delete Amazon RDS PostgreSQL Database and Check Snapshots

1. Open **Aurora and RDS** → select **Databases**.
2. Select **`exammaker-dev-pg`** (`PostgreSQL`, `db.t4g.micro`). If **Deletion protection** was enabled, choose **Modify**, uncheck it, and select **Apply immediately** before deleting.
3. Click **Actions** → **Delete**.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/02-rds-select-delete.png" alt="Select Delete on the Amazon RDS PostgreSQL database">

4. In the confirmation dialog:
   - **Uncheck** `Create final snapshot` to avoid snapshot storage fees.
   - **Uncheck** `Retain automated backups` to avoid retaining billable backups.
   - Type `delete me` into the confirmation field and click **Delete**.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/03-rds-confirm-delete.png" alt="Confirm RDS deletion without final snapshot or automated backups">

{{% notice warning %}}
**Additional Check (Manual Snapshots):** Manual snapshots created before migrations or recovery drills are not automatically deleted when the DB instance is removed. Go to **Snapshots → Manual** and delete any remaining project snapshots via **Actions → Delete snapshot**.
{{% /notice %}}

## Step 3: Terminate EC2 Instance and Check Unattached EBS Volumes

1. Open **EC2** → select **Instances**.
2. Select **`aem-exammaker-ec2`** (`t4g.small`).
3. Click **Instance state** → **Terminate (delete) instance**.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/04-ec2-select-terminate.png" alt="Select Terminate on the EC2 instance">

4. In the confirmation dialog, verify `Termination protection: Disabled` and that the root EBS volume (`30 GiB gp3`) will be deleted with the instance, then click **Terminate (delete)**.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/05-ec2-confirm-terminate.png" alt="Confirm EC2 termination and root EBS deletion">

{{% notice warning %}}
**Additional Check (Unattached EBS Volumes):** After the instance reaches `Terminated`, open **Elastic Block Store → Volumes** and filter by `Volume state = Available`. Delete any detached project volume via **Actions → Delete volume** to avoid storage charges.
{{% /notice %}}

## Step 4: Release Static Elastic IP Address — *Most Important*

AWS charges **$0.005/hour (about $3.65/month)** for every Public IPv4/Elastic IP allocated to an account, even after the associated EC2 instance is terminated.

1. In the **EC2** console, open **Network & Security → Elastic IPs**.
2. Select the project **`aem-exammaker-eip`** address after the EC2 instance reaches `Terminated` (or disassociate it first).
3. Click **Actions** → **Release Elastic IP addresses** → **Release**.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/06-eip-release.png" alt="Release the project Elastic IP address">

## Step 5: Audit High-Cost Network Resources and Clean Up Supporting Services

1. **Verify zero Load Balancers and NAT Gateways:**
   - Check **EC2 → Load Balancing → Load Balancers** and confirm the list is empty.
   - Check **VPC → NAT gateways** and confirm the list is empty.

<img src="/fcj-workshop-template/images/5-Workshop/5.16-cleanup/07-lb-nat-audit.png" alt="Verify zero load balancers and NAT gateways">

2. **Clean up remaining configuration and monitoring services:**
   - **Route 53:** if a Hosted Zone is used, delete project `A`/`CNAME` records and the Hosted Zone.
   - **CloudWatch & SNS:** delete `/exammaker/dev/app`, the 10 `exammaker-dev-*` alarms, and `exammaker-dev-alerts`.
   - **SQS:** delete `exammaker-dev-ai-jobs` and `exammaker-dev-ai-jobs-dlq`.
   - **Cognito:** delete the `exammaker-dev-users` User Pool.
   - **SSM Parameter Store:** delete parameters under `/exammaker/dev/*` and `/exammaker-ops/dev/*`.
   - **IAM & OIDC:** delete the project IAM roles (`aem-exammaker-ec2-role`, `aem-github-*-deploy-role`), then delete the GitHub OIDC provider `token.actions.githubusercontent.com` after confirming no other repository uses it.
   - **VPC:** delete `aem-demo-vpc` after confirming it is no longer shared.
   - **Final verification:** after 24 hours, open **AWS Billing and Cost Management → Bills** and confirm that no services continue accruing hourly charges.
