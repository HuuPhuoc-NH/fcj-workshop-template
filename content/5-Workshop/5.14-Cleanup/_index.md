---
title : "Clean up"
weight : 14
chapter : false
pre : " <b> 5.14. </b> "
aliases:
  - "/en/5-workshop/5.14-section/"
  - "/en/5-workshop/5.16-section/"
  - "/en/5-workshop/5.15-cleanup/"
  - "/en/5-workshop/5.16-cleanup/"
---

This guide covers the complete teardown procedure for all **AI Exam Maker** infrastructure resources (provisioned across **Sections 5.3 through 5.12**) in the **`ap-southeast-1` (Singapore)** region after completing the demo and project evaluation, ensuring zero unexpected background charges.

{{% notice warning %}}
Clean up after the demo and after retaining required data, backups, logs and submission evidence. Omit/delete snapshots only after deciding that their data need not be kept. Before deleting the OIDC provider, inspect every role/repository sharing it; retain the provider if any remain and delete only the project-specific roles.
{{% /notice %}}

{{% notice info %}}
**Operational Note (if only pausing overnight before the demo day):**
When you only choose `Stop temporarily` on **Amazon RDS (`exammaker-dev-pg`)**, AWS keeps the stopped state for a maximum of **7 days** and will **automatically restart the database after 7 days**, resuming hourly billing. Therefore, once the workshop / demo is finished, you must execute the **complete Cleanup procedure** in the reverse dependency order below.
{{% /notice %}}

---

#### Step 1: Empty and Delete the 2 Storage S3 Buckets (Created in Section 5.4; Used in Section 5.10)

Amazon S3 does not allow deleting a non-empty bucket directly, so each bucket must be emptied (`Empty`) before deletion (`Delete`):

1. Open **Amazon S3** → in the left navigation pane, select **General purpose buckets** `(1)`.
2. Select the 2 project buckets in the `ap-southeast-1` region one by one `(2)`: **`aem-dev-frontend-artifacts-<unique-suffix>`** (static frontend release packages) and **`aem-dev-backend-artifacts-<unique-suffix>`** (backend release artifacts).
3. Click **Empty** `(3)` → enter `permanently delete` to remove all objects and versions inside.
4. Return to the bucket list, select each bucket again, and click **Delete** `(4)` to permanently remove it.

![Empty and Delete S3 Buckets]({{< relurl "images/workshop-evidence/5.14-cleanup/01-empty-and-delete-s3-buckets.png" >}})

---

#### Step 2: Delete Amazon RDS PostgreSQL Database, Snapshots & DB Subnet Group (Created in Section 5.5)

1. Open **Aurora and RDS** → in the left navigation pane, select **Databases** `(1)`.
2. Select the **`exammaker-dev-pg`** (`PostgreSQL 16.13`, `db.t4g.micro`) instance `(2)` *(Note: if `Deletion protection` was enabled before the demo, click **Modify** → uncheck *Enable deletion protection* → select *Apply immediately* before deleting)*.
3. Click **Actions** `(3)` → select **Delete** `(4)`.

![Select Delete on Amazon RDS PostgreSQL]({{< relurl "images/workshop-evidence/5.14-cleanup/02-select-delete-on-amazon-rds-postgresql.png" >}})

4. In the **Delete exammaker-dev-pg instance** confirmation dialog:
   - **Uncheck** `Create final snapshot` (avoids \$0.095/GB-month snapshot storage fees).
   - **Uncheck** `Retain automated backups` (prevents retaining billable automated backups after deletion).
   - Type `delete me` into the confirmation field and click **Delete**.
5. Once `exammaker-dev-pg` is completely deleted, open **Subnet groups** in the left menu, select **`exammaker-dev-db-subnets`**, and click **Delete** (releasing the private subnet associations prior to deleting the VPC in Step 5).

![Confirm RDS deletion without final snapshot or automated backups]({{< relurl "images/workshop-evidence/5.14-cleanup/03-confirm-rds-deletion-without-final-snapshot-or-automated-backups.png" >}})

{{% notice warning %}}
**Additional Check (Manual Snapshots):** Manual snapshots created before major migrations or recovery drills **are not automatically deleted** when the DB instance is removed. After the step above, go to **Snapshots → Manual tab** in the left menu and delete any remaining project snapshots via **Actions → Delete snapshot**.
{{% /notice %}}

---

#### Step 3: Terminate EC2 Instance & Check Unattached EBS Volumes (Created in Section 5.9)

1. Open **EC2** → in the left navigation pane, select **Instances** `(1)`.
2. Check the **`aem-exammaker-ec2`** (`t4g.small`, `<EC2_INSTANCE_ID>`) instance `(2)`.
3. Click **Instance state** (next to **Actions**) `(3)` → select **Terminate (delete) instance** `(4)`.

![Select Terminate on EC2 instance aem-exammaker-ec2]({{< relurl "images/workshop-evidence/5.14-cleanup/04-select-terminate-on-ec2-instance-aem-exammaker-ec2.png" >}})

4. In the **Terminate (delete) instance** confirmation dialog, verify `Termination protection: Disabled` and the default notice stating that the root EBS volume (`30 GiB gp3`, `<EBS_VOLUME_ID>`) will be automatically deleted with the instance, then click **Terminate (delete)**.

![Confirm EC2 termination along with root EBS volume]({{< relurl "images/workshop-evidence/5.14-cleanup/05-confirm-ec2-termination-along-with-root-ebs-volume.png" >}})

{{% notice warning %}}
**Additional Check (Unattached EBS Volumes):** Once the EC2 instance transitions completely to `Terminated`, open **Elastic Block Store → Volumes** in the left menu and filter by `Volume state = Available` (detached volumes not attached to any instance). If any `Available` volumes remain, select **Actions → Delete volume** to avoid \$0.096/GB-month storage charges.
{{% /notice %}}

---

#### Step 4: Release Static Elastic IP Address — *Most Important* (Created in Section 5.9)

AWS charges **\$0.005/hour (~\$3.65/month)** for every Public IPv4 / Elastic IP address allocated to an account, even after the associated EC2 instance has been terminated.

1. In the **EC2** console, scroll down the left menu to **Network & Security → Elastic IPs** `(1)`.
2. Check the project's **`aem-exammaker-eip`** (`<ELASTIC_IP>`) address `(2)` *(ensure this is performed after the EC2 instance reaches `Terminated`, or select **Actions → Disassociate Elastic IP address** first)*.
3. Click **Actions** `(3)` → select **Release Elastic IP addresses** `(4)` → click **Release** to return the IP address to AWS.

![Release Elastic IP aem-exammaker-eip]({{< relurl "images/workshop-evidence/5.14-cleanup/06-release-elastic-ip-aem-exammaker-eip.png" >}})

---

#### Step 5: Audit Network Resources & Clean Up All Supporting Services (`5.3` → `5.12`)

1. **Verify Zero Load Balancers & NAT Gateways:**
   - Check **EC2 → Load Balancing → Load Balancers** to confirm the list is empty (`0 load balancers`).
   - Check **VPC → NAT gateways** to confirm the list is empty (`0 NAT gateways` — adhering to the \$200 budget-optimized architecture).

![Verify zero Load Balancers in ap-southeast-1]({{< relurl "images/workshop-evidence/5.14-cleanup/07-verify-zero-load-balancers-in-ap-southeast-1.png" >}})

2. **Clean Up Remaining Configuration, Identity, Networking & Monitoring Services (100% Aligned with Sections 5.3 to 5.12):**
   - **Amazon CloudWatch & SNS (Section 5.11):** delete the 10 `exammaker-dev-*` Alarms, delete the `/exammaker/dev/app` Log Group (and its 4 Metric Filters), and delete the `exammaker-dev-alerts` SNS Topic.
   - **Amazon SQS (Section 5.6):** delete the 2 queues `exammaker-dev-ai-jobs` and `exammaker-dev-ai-jobs-dlq`.
   - **Amazon Cognito (Section 5.7):** delete the Cognito Domain prefix `exammaker-dev-<unique-prefix>`, then delete the `exammaker-dev-users` User Pool (`ap-southeast-1_<POOL_ID>`).
   - **AWS Systems Manager Parameter Store (Section 5.8):** delete all 31 configuration parameters under `/exammaker/dev/*` and 2 operational secrets under `/exammaker-ops/dev/*` (33 parameters total).
   - **AWS IAM & GitHub OIDC (Section 5.4):** delete the 3 project IAM roles (`aem-exammaker-ec2-role`, `aem-github-backend-deploy-role`, `aem-github-frontend-deploy-role`) and remove the `token.actions.githubusercontent.com` OIDC Identity Provider.
   - **Amazon VPC (Section 5.3):** once EC2 and RDS are terminated, navigate to **VPC → Your VPCs**, select **`aem-demo-vpc`** (`10.20.0.0/16`) → **Actions → Delete VPC** (automatically removing the 3 Subnets `aem-public-a`, `aem-private-a`, `aem-private-b`, 2 Route Tables `aem-public-rt`, `aem-private-rt`, Internet Gateway `aem-demo-igw`, and 2 Security Groups `aem-ec2-sg`, `aem-rds-sg`).
   - **AWS Budgets (Section 5.12) & Final Billing Check:** keep (or delete) `exammaker-200usd-budget`, and after 24 hours open **AWS Billing and Cost Management → Bills** to confirm no services continue accruing hourly charges.
