---
title : "Amazon RDS PostgreSQL 16 Database Setup"
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
aliases:
  - "/en/5-workshop/5.5-section/"
---

With `aem-demo-vpc`, the 2 Private Subnets (`aem-private-a`, `aem-private-b`), and `aem-rds-sg` created in **Section 5.3**, we now deploy the **Amazon RDS PostgreSQL 16.13** database (`exammaker-dev-pg`) isolated inside the private subnets using an ARM64 Graviton `db.t4g.micro` instance, `20 GiB gp3` encrypted storage (`aws/rds`, \$0), and 3-day automated backups.

---

### 1. Create DB Subnet Group from the 2 Private Subnets (From Section 5.3)

#### Step 1: Create a DB Subnet Group Across 2 Availability Zones

1. Open **Aurora and RDS** → select **Subnet groups → Create DB subnet group**.
2. Configure the subnet group settings:
  * *Name:* `exammaker-dev-db-subnets`
  * *Description:* `Private DB subnet group for AI Exam Maker (dev)`
  * *VPC:* `aem-demo-vpc` (`10.20.0.0/16` — provisioned in Section 5.3)
  * *Availability Zones:* select 2 AZs (`ap-southeast-1b` and `ap-southeast-1c`).

![Create DB Subnet Group exammaker-dev-db-subnets]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/01-create-db-subnet-group-exammaker-dev-db-subnets.png" >}})

#### Step 2: Attach Only the 2 Private Subnets (Isolated from Internet)

Select strictly the **2 Private Subnets** associated with `aem-private-rt` (no Internet Gateway route and zero NAT Gateways):
* *Private Subnet 1 (`aem-private-a`):* AZ `ap-southeast-1b` · CIDR `10.20.11.0/24`
* *Private Subnet 2 (`aem-private-b`):* AZ `ap-southeast-1c` · CIDR `10.20.12.0/24`

Click **Create** to finish.

![Attach 2 Private Subnets 10.20.11.0/24 and 10.20.12.0/24]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/02-attach-2-private-subnets-10-20-11-0-24-and-10-20-12-0-24.png" >}})

---

### 2. Select PostgreSQL 16 Engine, Single-AZ & Credentials

#### Step 1: Choose Creation Method & Template

1. Open **Aurora and RDS → Databases → Create database**.
2. Select:
  * *Database creation method:* `Full configuration`
  * *Engine type:* `PostgreSQL`
  * *Templates:* `Dev/Test`

![Select Full configuration, PostgreSQL, and Dev/Test template]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/03-select-full-configuration-postgresql-and-dev-test-template.png" >}})

#### Step 2: Select Single-AZ Deployment for Cost Efficiency

Under **Availability and durability**, select `Single-AZ DB instance deployment (1 instance)` (**99.5% uptime**, `MultiAZ = false`) to avoid doubling hourly compute costs during dev/demo.

![Select Single-AZ DB instance deployment]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/04-select-single-az-db-instance-deployment.png" >}})

#### Step 3: Select PostgreSQL 16 Version & Master Credentials

* *Engine version:* `PostgreSQL 16.13-R2` (Disable **RDS Extended Support** to avoid extra extended-support fees).
* *DB instance identifier:* `exammaker-dev-pg`
* *Master username:* `exammaker_admin`
* *Credentials management:* `Self managed` (master password stored securely as a `SecureString` in SSM Parameter Store in Section 5.8).

![Configure PostgreSQL 16.13-R2, exammaker-dev-pg, and exammaker_admin]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/05-configure-postgresql-16-13-r2-exammaker-dev-pg-and-exammaker-admin.png" >}})

---

### 3. Configure db.t4g.micro, gp3 20 GiB & Private Network

#### Step 1: Select `db.t4g.micro` Instance Class & `gp3` Storage

1. **DB instance class:** select `Burstable classes (includes t classes)` → `db.t4g.micro` (**2 vCPUs, 1 GiB RAM**, EBS Bandwidth up to **2,085 Mbps**, Network up to **5 Gbps**, ~\$0.020/hour).
2. **Storage type & Capacity:** `General Purpose SSD (gp3)`, **Allocated storage = `20` GiB** (Baseline **3,000 IOPS**, **125 MiBps**).
3. **Storage autoscaling:** `Enabled`, capped at **Maximum storage threshold = `40` GiB** to prevent runaway storage costs.

![Configure db.t4g.micro instance and gp3 20 GiB storage]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/06-configure-db-t4g-micro-instance-and-gp3-20-gib-storage.png" >}})

#### Step 2: Configure Private Connectivity & Security Group `aem-rds-sg`

* *VPC:* `aem-demo-vpc`
* *DB subnet group:* `exammaker-dev-db-subnets`
* *Public access:* `No` (`PubliclyAccessible = false` — never expose the database with a Public IP).
* *VPC security group:* select `Existing` → **`aem-rds-sg`** (created in Section 5.3, allowing TCP port `5432` strictly from `aem-ec2-sg`).

![Configure Private networking, Public access No, and Security Group aem-rds-sg]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/07-configure-private-networking-public-access-no-and-security-group-aem-rds.png" >}})

---

### 4. Configure Database exammaker, KMS Encryption & Automated Backups

#### Configure Initial Database, KMS Encryption & 3-Day Automated Backups

Expand **Additional configuration** and set the security and backup parameters:
* *Initial database name:* `exammaker`
* *DB parameter group:* `default.postgres16` (enforces encrypted connections via `rds.force_ssl = 1`).
* *Encryption:* `Enable encryption` using the AWS managed KMS key `(default) aws/rds` (**\$0**).
* *Automated Backup:* `Enabled`
  * *Backup retention period:* `3` days (stays well within the 20 GB free backup storage allocation).
  * *Backup window:* `13:00` UTC (`20:00` Vietnam time), **Duration = `0.5` hours** (30 minutes).

Click **Create database** to launch `exammaker-dev-pg` and record its **Endpoint** once `Available` for SSM Parameter Store configuration in Section 5.8.

![Configure exammaker database, aws/rds encryption, and 3-day automated backups]({{< relurl "images/workshop-evidence/5.5-rds-postgresql/08-configure-exammaker-database-aws-rds-encryption-and-3-day-automated-back.png" >}})

---

### 5. Verification via AWS CLI

```bash
# Run the automated RDS PostgreSQL 16 verification script
./infra/rds/verify-rds.sh

# Or verify status, private access, and encryption via AWS CLI
aws rds describe-db-instances \
  --db-instance-identifier exammaker-dev-pg \
  --region ap-southeast-1 \
  --query 'DBInstances[0].{Status:DBInstanceStatus,EngineVer:EngineVersion,Class:DBInstanceClass,Storage:AllocatedStorage,MaxStorage:MaxAllocatedStorage,Public:PubliclyAccessible,Encrypted:StorageEncrypted,MultiAZ:MultiAZ,BackupDays:BackupRetentionPeriod}'
```

{{% notice tip %}}
**Cost & Security Pillar Rationale:**
- Isolating RDS strictly inside **2 Private Subnets** (`PubliclyAccessible = false`) without a NAT Gateway saves over **\$32/month** while blocking all public Internet access.
- Disabling **RDS Extended Support** and using **Single-AZ `db.t4g.micro`** keeps instance compute costs at **~\$0.020/hour** (**\$9.60/month** on the 480 hours/month schedule, plus **\$3.24/month** for 20 GB storage & backup snapshot as specified in the project specification), with Storage Autoscaling capped at `40 GiB`.
{{% /notice %}}
