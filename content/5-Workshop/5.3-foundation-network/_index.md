---
title: "Foundation Network: VPC, Subnets, Route Tables & Security Groups"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases:
  - "/en/5-workshop/5.3-section/"
---

In this first implementation section, we build the networking and perimeter security foundation on **Amazon VPC** in **`ap-southeast-1` (Singapore)**: the `aem-demo-vpc` (`10.20.0.0/16`), isolated Public and Private Subnets across 3 Availability Zones, dedicated Route Tables, Internet Gateway `aem-demo-igw`, **zero NAT Gateways (\$0)**, and 2 least-privilege Security Groups (`aem-ec2-sg` and `aem-rds-sg`).

{{% notice info %}}
**Why Section `5.3` Must Be Provisioned First:**
In AWS, **Amazon RDS PostgreSQL (`5.5`)** and **Amazon EC2 (`5.9`)** cannot be created until the VPC, Public/Private Subnets, and Security Group pair (`aem-ec2-sg` → `aem-rds-sg`) exist. Building this network foundation first guarantees strict private database isolation from day one.
{{% /notice %}}

---

### 1. VPC, 3 Subnets, Internet Gateway & Route Tables

#### Target Network Topology in AWS (`ap-southeast-1`)

* *VPC:* `aem-demo-vpc` — CIDR `10.20.0.0/16`, with both `DNS hostnames = Enabled` and `DNS resolution = Enabled`.
* *Public Subnet (Web/App Tier):*
  * `aem-public-a` (`ap-southeast-1a`) — CIDR `10.20.1.0/24`
* *2 Private Subnets (RDS Database Tier Across 2 AZs):*
  * `aem-private-a` (`ap-southeast-1b`) — CIDR `10.20.11.0/24`
  * `aem-private-b` (`ap-southeast-1c`) — CIDR `10.20.12.0/24`
* *Internet Gateway:* `aem-demo-igw` attached to `aem-demo-vpc`.
* *Public Route Table (`aem-public-rt`):* associated with `aem-public-a`, containing local route `10.20.0.0/16 → local` and default route `0.0.0.0/0 → aem-demo-igw`.
* *Private Route Table (`aem-private-rt`):* associated with `aem-private-a` and `aem-private-b`, **retaining only the local route `10.20.0.0/16 → local`**.
* *Cost Optimization (No-NAT Architecture):* The NAT Gateway inventory is empty (`0 NAT gateways`), saving over **\$32/month** in fixed hourly charges.

#### Step 1: Verify VPC, Subnets & Route Tables

1. Open **VPC → Your VPCs**, select `aem-demo-vpc` (`10.20.0.0/16`), and confirm `Available` state with `DNS hostnames` and `DNS resolution` enabled.
2. Open **Subnets** and verify that `aem-public-a` (`10.20.1.0/24` in `ap-southeast-1a`) is separated from the two private subnets `aem-private-a` (`10.20.11.0/24` in `ap-southeast-1b`) and `aem-private-b` (`10.20.12.0/24` in `ap-southeast-1c`).

![aem-demo-vpc 10.20.0.0/16 details]({{< relurl "images/workshop-evidence/5.3-foundation-network/01-aem-demo-vpc-10-20-0-0-16-details.png" >}})

*Figure 5.3-1. VPC details for `aem-demo-vpc` (`10.20.0.0/16`).*

3. Open **Route tables → `aem-public-rt`** and confirm the active `0.0.0.0/0` route pointing to Internet Gateway `aem-demo-igw`:

![Public route table aem-public-rt and Internet Gateway route]({{< relurl "images/workshop-evidence/5.3-foundation-network/02-public-route-table-aem-public-rt-and-internet-gateway-route.png" >}})

*Figure 5.3-2. Public route table (`aem-public-rt`) routing Internet traffic through the Internet Gateway.*

4. Open **Route tables → `aem-private-rt`** and confirm that the two private subnets carry only the internal `10.20.0.0/16 → local` route, with zero Internet or NAT Gateway routes:

![Private route table aem-private-rt with local-only routing]({{< relurl "images/workshop-evidence/5.3-foundation-network/03-private-route-table-aem-private-rt-with-local-only-routing.png" >}})

*Figure 5.3-3. Private route table (`aem-private-rt`) isolating the database tier.*

---

### 2. Least-Privilege Security Groups

The architecture enforces strict perimeter boundaries via **Security Group Chaining**:
* **`aem-ec2-sg`** *(EC2 origin for AI Exam Maker)*:
  * **Inbound:** Allows HTTP `TCP 80` (`0.0.0.0/0`) and HTTPS `TCP 443` (`0.0.0.0/0`) only.
  * **SSH-Free Posture:** **SSH port `TCP 22` is completely omitted** — all server administration uses **AWS Systems Manager Session Manager**.
* **`aem-rds-sg`** *(PostgreSQL access from EC2 only)*:
  * **Inbound:** Permits PostgreSQL `TCP 5432` strictly from the security-group ID of **`aem-ec2-sg`**.

#### Step 2: Verify `aem-ec2-sg` and `aem-rds-sg` Security Boundaries

1. Open **EC2 → Network & Security → Security Groups → `aem-ec2-sg`** and verify that **Inbound rules** contain only ports `80` and `443` (no port `22` rule):

![EC2 Security Group aem-ec2-sg inbound rules]({{< relurl "images/workshop-evidence/5.3-foundation-network/04-ec2-security-group-aem-ec2-sg-inbound-rules.png" >}})

*Figure 5.3-4. `aem-ec2-sg` inbound rules exposing only HTTP/HTTPS with port 22 closed.*

2. Open **`aem-rds-sg`** and verify that **Inbound rules** allow `PostgreSQL (TCP 5432)` exclusively from `aem-ec2-sg`:

![RDS Security Group aem-rds-sg inbound rules]({{< relurl "images/workshop-evidence/5.3-foundation-network/05-rds-security-group-aem-rds-sg-inbound-rules.png" >}})

*Figure 5.3-5. `aem-rds-sg` accepting PostgreSQL 5432 connections strictly from `aem-ec2-sg`.*

---

### 3. Runbook Documentation & AWS CLI Verification

The networking runbook and scripts are tracked under `docs/aws-o2-vpc-security-groups.md` and `infra/`:

![Repository documentation and infrastructure folder]({{< relurl "images/workshop-evidence/5.3-foundation-network/06-repository-documentation-and-infrastructure-folder.png" >}})

*Figure 5.3-6. Repository runbook documentation and infrastructure directory.*

Run the following AWS CLI commands to verify the VPC, 3 Subnets, 0 NAT Gateways, and 2 Security Groups:

```bash
# Verify VPC aem-demo-vpc (10.20.0.0/16)
aws ec2 describe-vpcs \
  --filters "Name=tag:Name,Values=aem-demo-vpc" \
  --region ap-southeast-1 \
  --query 'Vpcs[*].{VpcId:VpcId,Cidr:CidrBlock,State:State}'

# Verify 3 Subnets (aem-public-a, aem-private-a, aem-private-b)
aws ec2 describe-subnets \
  --filters "Name=tag:Name,Values=aem-*" \
  --region ap-southeast-1 \
  --query 'Subnets[*].{Name:Tags[?Key==`Name`]|[0].Value,Cidr:CidrBlock,AZ:AvailabilityZone}' \
  --output table

# Verify 2 Security Groups (aem-ec2-sg and aem-rds-sg)
aws ec2 describe-security-groups \
  --filters "Name=group-name,Values=aem-ec2-sg,aem-rds-sg" \
  --region ap-southeast-1 \
  --query 'SecurityGroups[*].{Name:GroupName,GroupId:GroupId,Description:Description}' \
  --output table
```

{{% notice tip %}}
**Section 5.3 Completion Checklist (Required by Section 5.5 RDS and Section 5.9 EC2):**
1. VPC `aem-demo-vpc` (`10.20.0.0/16`) is **Available** with DNS hostnames & DNS resolution enabled.
2. Subnets `aem-public-a` (`10.20.1.0/24` in `1a`), `aem-private-a` (`10.20.11.0/24` in `1b`), and `aem-private-b` (`10.20.12.0/24` in `1c`) are active.
3. `aem-public-rt` routes via `aem-demo-igw`; `aem-private-rt` is local-only (**0 NAT Gateways**).
4. `aem-ec2-sg` exposes ports 80/443 only (no port 22); `aem-rds-sg` allows port 5432 strictly from `aem-ec2-sg`.
{{% /notice %}}
