---
title: "Foundation Network & Security Evidence"
weight: 12
chapter: false
pre: " <b> 5.12. </b> "
---

# Foundation Network & Security Evidence

This evidence records the AWS networking foundation delivered for O2: a dedicated `aem-demo-vpc`, public and private subnets, separate route tables, no NAT Gateway, and least-privilege security groups.

## VPC, subnets, and routing

- **VPC:** `aem-demo-vpc` with CIDR `10.20.0.0/16`.
- **Subnets:** `aem-public-a`, `aem-private-a`, and `aem-private-b`.
- **Public route table:** default route `0.0.0.0/0` to the Internet Gateway; the private route table keeps only the local VPC route.
- **Cost control:** the NAT Gateway list is empty, matching the no-NAT architecture.

![aem-demo-vpc details](/fcj-workshop-template/images/5.12_1-vpc.png)

*Figure 5.12-1. VPC details.*

![Public route table](/fcj-workshop-template/images/5.12_3-public-route-table-details.png)

*Figure 5.12-2. Public route table and Internet Gateway route.*

![Private route table](/fcj-workshop-template/images/5.12_4-private-route-table-details.png)

*Figure 5.12-3. Private route table with local-only routing.*

## Security-group evidence

- `aem-ec2-sg` exposes HTTP/HTTPS only; SSH port 22 is not opened.
- `aem-rds-sg` permits PostgreSQL 5432 only from `aem-ec2-sg`.

![EC2 security group rules](/fcj-workshop-template/images/5.12_5-ec2-security-group-rules.png)

*Figure 5.12-4. EC2 security group rules.*

![RDS security group rule](/fcj-workshop-template/images/5.12_6-rds-security-group-rules.png)

*Figure 5.12-5. RDS PostgreSQL access restricted to the EC2 security group.*

## Repository evidence

The implementation and runbook are kept in `docs/aws-o2-vpc-security-groups.md` and `infra/`; real IDs and ARNs are not hard-coded in the documentation.

![Repository documentation](/fcj-workshop-template/images/5.12_7-github-docs.png)

*Figure 5.12-6. Repository documentation and infrastructure folders.*
