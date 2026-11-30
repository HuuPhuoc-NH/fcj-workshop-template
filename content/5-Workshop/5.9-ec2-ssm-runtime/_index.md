---
title: "EC2, EBS, Elastic IP & SSM Runtime"
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
aliases:
  - /5-workshop/5.12-ec2-ssm-runtime/
  - /vi/5-workshop/5.12-ec2-ssm-runtime/
---

This section records O3: a small EC2 runtime, its encrypted EBS root volume, the project Elastic IP, SSM Session Manager access, and the least-privilege instance profile.

The evidence is organized from compute to storage, network identity, and administration. Together, these checks show that the runtime is reachable for the demo without opening SSH or keeping a long-lived private key.

## Runtime evidence at a glance

| Resource | Expected configuration | Verification |
| --- | --- | --- |
| EC2 | `aem-exammaker-ec2`, `t4g.small`, running | Instance state and health checks |
| Root storage | Encrypted gp3, 30 GiB, `/dev/xvda` | Storage tab / EBS volume |
| Network identity | Project Elastic IP in `ap-southeast-1` | Elastic IP inventory |
| Administration | SSM managed node, no inbound SSH | Systems Manager Fleet Manager |
| Permissions | EC2-trusted role with project-scoped access | IAM role and policies |

## Step 1: Verify the EC2 runtime

Open **EC2 → Instances**, select `aem-exammaker-ec2`, and confirm the instance is running, the status checks have passed, and the instance type is `t4g.small`. The private address is used for communication inside the VPC while the public/Elastic IP provides the stable demo endpoint.

![Running EC2 instance](/fcj-workshop-template/images/5.12_1-ec2-instance.png)

*Figure 5.12-1. Project EC2 instance in a running state.*

The instance overview should also show the expected public and private addresses, availability zone, and instance identity. These values are evidence of the deployed runtime; credentials and complete ARNs are intentionally excluded from the Workshop.

![EC2 instance overview](/fcj-workshop-template/images/5.12_2-ec2-instance-overview.png)

*Figure 5.12-2. EC2 overview with runtime state and network addresses.*

## Step 2: Verify encrypted EBS storage

From the instance **Storage** tab, confirm that the root device is `/dev/xvda`, the volume type is `gp3`, the size is 30 GiB, and encryption is enabled. Encrypted root storage protects the runtime disk without changing the application deployment flow.

![EBS volume overview](/fcj-workshop-template/images/5.12_3-ebs-volume.png)

*Figure 5.12-3. The project root EBS volume and its storage settings.*

## Step 3: Verify the static network identity

Open **EC2 → Network & Security → Elastic IPs** and confirm that the project Elastic IP remains associated with the runtime. A stable address prevents the HTTPS endpoint from changing when the instance is restarted during testing.

The public subnet and route-table evidence in section 5.11 complements this check: the EC2 host is public, while the RDS security group remains restricted to the EC2 security group.

## Step 4: Verify SSH-free administration with SSM

Open **Systems Manager → Fleet Manager → Managed nodes** and confirm that `aem-exammaker-ec2` is online. Use **Session Manager** for administrative sessions rather than opening inbound TCP port 22.

![SSM managed node overview](/fcj-workshop-template/images/5.12_4-ssm-managed-node.png)

*Figure 5.12-4. Systems Manager reports the project node as managed and online.*

## Step 5: Verify the instance profile

In **IAM → Roles**, open `aem-exammaker-ec2-role`. The trust relationship must be the EC2 service, and the attached permissions should be limited to the runtime needs: SQS, Bedrock, SSM, Cognito, and read access to the project Parameter Store/S3 artifacts.

The runbook source is `docs/aws-o3-ec2-ssm.md`. The final acceptance check is: the instance is healthy, storage is encrypted, the Elastic IP is stable, SSM is online, and port 22 is not required.

{{% notice tip %}}
The important operational result is not only that the instance is running. It is reachable through SSM, uses encrypted storage, has a stable public identity, and operates without long-lived SSH credentials.
{{% /notice %}}
