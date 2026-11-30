---
title: "Amazon RDS PostgreSQL 16 Setup"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
aliases:
  - /5-workshop/5.4-rds-postgresql/
  - /vi/5-workshop/5.4-rds-postgresql/
---

In this section, we deploy an **Amazon RDS PostgreSQL 16.13-R2** database (`exammaker-dev-pg`) isolated inside 2 **Private Subnets** (`aem-private-a` and `aem-private-b`) of `aem-demo-vpc`, using the ARM64 Graviton `db.t4g.micro` instance class, **20 GiB gp3** storage, `aws/rds` encryption ($0), and 3-day automated backups.

---

## 1. Create DB Subnet Group

### Step 1: Create a DB Subnet Group Across 2 Availability Zones

1. Open **Aurora and RDS** → select **Subnet groups** → click **Create DB subnet group**.
2. Configure the subnet group settings:

   - **Name:** `exammaker-dev-db-subnets`
   - **Description:** `Private DB subnet group for AI Exam Maker (dev)`
   - **VPC:** `aem-demo-vpc` (`10.20.0.0/16` — 3 Subnets, 3 Availability Zones)
   - **Availability Zones:** select 2 AZs (`ap-southeast-1b` and `ap-southeast-1c`).

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-4.png" alt="Create DB Subnet Group exammaker-dev-db-subnets">

### Step 2: Attach Only the 2 Private Subnets (Isolated from Internet)

Select strictly the **2 Private Subnets** with no Internet Gateway route (and zero NAT Gateways, saving over $32/month):

- **Private Subnet 1** (`aem-private-a`): AZ `ap-southeast-1b`, CIDR `10.20.11.0/24`
- **Private Subnet 2** (`aem-private-b`): AZ `ap-southeast-1c`, CIDR `10.20.12.0/24`

Click **Create** to finish.

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-4.2.png" alt="Attach two private subnets">

---

## 2. Select PostgreSQL 16 Engine, Single-AZ & Credentials

### Step 1: Choose Creation Method & Template

1. Open **Aurora and RDS** → **Databases** → **Create database**.
2. Select:

   - **Database creation method:** `Full configuration`
   - **Engine type:** `PostgreSQL`
   - **Templates:** `Dev/Test`

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-5.png" alt="Select Full configuration, PostgreSQL, and Dev/Test template">

### Step 2: Select Single-AZ Deployment for Cost Efficiency

Under **Availability and durability**, select **Single-AZ DB instance deployment (1 instance)** (`99.5% uptime`, `MultiAZ = false`) to avoid doubling hourly compute costs during dev/demo.

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-5.2.png" alt="Select Single-AZ DB instance deployment">

### Step 3: Select PostgreSQL 16 Version & Master Credentials

- **Engine version:** `PostgreSQL 16.13-R2` (disable **RDS Extended Support** to avoid extra extended-support fees).
- **DB instance identifier:** `exammaker-dev-pg`
- **Master username:** `exammaker_admin`
- **Credentials management:** `Self managed` (store the master password securely as a `SecureString` in SSM Parameter Store).

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-5.4.png" alt="Configure PostgreSQL 16.13-R2 and credentials">

---

## 3. Configure db.t4g.micro, gp3 20 GiB & Private Network

### Step 1: Select db.t4g.micro Instance Class & gp3 Storage

1. **DB instance class:** select **Burstable classes (includes t classes)** → `db.t4g.micro` (2 vCPUs, 1 GiB RAM, EBS bandwidth up to 2,085 Mbps, network up to 5 Gbps, ~$0.020/hour).
2. **Storage type & capacity:** `General Purpose SSD (gp3)`, **Allocated storage = 20 GiB** (baseline 3,000 IOPS, 125 MiBps).
3. **Storage autoscaling:** **Enabled**, capped at **Maximum storage threshold = 40 GiB** to prevent runaway storage costs.

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-6.png" alt="Configure db.t4g.micro and gp3 storage">

### Step 2: Configure Private Connectivity & Security Group

Configure the database network as follows:

- **VPC:** `aem-demo-vpc`
- **DB subnet group:** `exammaker-dev-db-subnets`
- **Public access:** `No` (never expose the database with a Public IP).
- **VPC security group:** select `aem-rds-sg` (allows TCP port `5432` strictly from the backend EC2 Security Group).

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-6.2.png" alt="Configure private networking and security group">

---

## 4. Configure Database exammaker, Encryption & Backup

### Configure Initial Database, KMS Encryption & Automated Backups

Expand **Additional configuration** and set the security and backup parameters:

- **Initial database name:** `exammaker`
- **DB parameter group:** `default.postgres16` (enforces encrypted connections via `rds.force_ssl = 1`).
- **Encryption:** **Enable encryption** using the AWS managed KMS key (default) `aws/rds` ($0).
- **Automated Backup:** **Enabled**
  - **Backup retention period:** `3 days` (within the 20 GiB free backup storage allocation).
  - **Backup window:** `13:00 UTC` (`20:00` Vietnam time), **Duration = 0.5 hours** (30 minutes).

<img src="/fcj-workshop-template/images/5-Workshop/5.4-rds-postgresql/sample-7.png" alt="Configure exammaker database, encryption, and backup">

Click **Create database** to launch `exammaker-dev-pg`.

---

## 5. Verification via AWS CLI

Run the automated RDS PostgreSQL 16 verification script:

```bash
# Run the automated RDS PostgreSQL 16 verification script
./infra/rds/verify-rds.sh

# Or verify status, private access, and encryption via AWS CLI
aws rds describe-db-instances \
  --db-instance-identifier exammaker-dev-pg \
  --region ap-southeast-1 \
  --query 'DBInstances[0].{Status:DBInstanceStatus,Class:DBInstanceClass,Public:PubliclyAccessible,Encrypted:StorageEncrypted,MultiAZ:MultiAZ}'
```

> **Tip — Cost & Security Pillar Rationale**
>
> - Isolating RDS strictly inside **2 Private Subnets** (`PubliclyAccessible = false`) without a NAT Gateway saves over $32/month while blocking public Internet access.
> - Disabling **RDS Extended Support** and using **Single-AZ `db.t4g.micro`** keeps compute costs around $0.020/hour, with Storage Autoscaling capped at 40 GiB.

