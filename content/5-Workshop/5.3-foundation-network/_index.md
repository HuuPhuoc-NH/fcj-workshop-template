---
title: "Foundation Network & Security Evidence"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases:
  - /5-workshop/5.11-foundation-network/
  - /vi/5-workshop/5.11-foundation-network/
---

This evidence records the AWS networking foundation delivered for O2: a dedicated `aem-demo-vpc`, public and private subnets, separate route tables, no NAT Gateway, and least-privilege security groups.

The goal is to keep the public entry point limited to the EC2 web tier while the database remains private. The screenshots below are read-only console evidence of the final network objects.

## VPC, subnets, and routing

- **VPC:** `aem-demo-vpc` with CIDR `10.20.0.0/16`.
- **Subnets:** `aem-public-a`, `aem-private-a`, and `aem-private-b`.
- **Public route table:** default route `0.0.0.0/0` to the Internet Gateway; the private route table keeps only the local VPC route.
- **Cost control:** the NAT Gateway list is empty, matching the no-NAT architecture.

### Step 1: Confirm the project VPC and subnet layout

In **VPC → Your VPCs**, select `aem-demo-vpc` and confirm that DNS hostnames and DNS resolution are enabled. Then open **Subnets** and verify that the `aem-public-a` subnet is separated from `aem-private-a` and `aem-private-b`.

![aem-demo-vpc details](/fcj-workshop-template/images/5.11_1-vpc.png)

*Figure 5.11-1. VPC details.*

![Public route table](/fcj-workshop-template/images/5.11_3-public-route-table-details.png)

*Figure 5.11-2. Public route table and Internet Gateway route.*

![Private route table](/fcj-workshop-template/images/5.11_4-private-route-table-details.png)

*Figure 5.11-3. Private route table with local-only routing.*

This split makes the intended traffic flow explicit: Internet-facing HTTP/HTTPS reaches the EC2 web tier, while RDS is placed in private subnets and is reachable only through the database security-group relationship.

## Security-group evidence

- `aem-ec2-sg` exposes HTTP/HTTPS only; SSH port 22 is not opened.
- `aem-rds-sg` permits PostgreSQL 5432 only from `aem-ec2-sg`.

### Step 2: Confirm the security boundaries

The EC2 group has web ingress rules but no port 22 rule. The RDS group uses the EC2 security-group ID as its source instead of opening PostgreSQL to the public Internet.

![EC2 security group rules](/fcj-workshop-template/images/5.11_5-ec2-security-group-rules.png)

*Figure 5.11-4. EC2 security group rules.*

![RDS security group rule](/fcj-workshop-template/images/5.11_6-rds-security-group-rules.png)

*Figure 5.11-5. RDS PostgreSQL access restricted to the EC2 security group.*

This is the evidence for O2: the application host can reach the database, but arbitrary Internet clients cannot.

## Repository evidence

The implementation and runbook are kept in `docs/aws-o2-vpc-security-groups.md` and `infra/`; real IDs and ARNs are not hard-coded in the documentation.

![Repository documentation](/fcj-workshop-template/images/5.11_7-github-docs.png)

*Figure 5.11-6. Repository documentation and infrastructure folders.*

### Verification checklist

1. VPC state is **Available** and uses `10.20.0.0/16`.
2. The public route table has an active Internet Gateway route.
3. The private route table has no NAT route.
4. EC2 has HTTP/HTTPS ingress only; RDS has PostgreSQL ingress from the EC2 group only.
