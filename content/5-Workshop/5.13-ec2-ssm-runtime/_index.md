---
title: "EC2, EBS, Elastic IP & SSM Runtime"
weight: 13
chapter: false
pre: " <b> 5.13. </b> "
---

This section records O3: the runtime EC2 instance, its encrypted root EBS volume, the static Elastic IP, SSM Session Manager connectivity, and the instance profile used for least-privilege AWS access.

The runtime is intentionally small for the cost-controlled demo. The following checks connect the compute instance, its storage, its network identity, and its administrative access into one auditable sequence.

## Step 1: Verify the EC2 runtime

- **EC2:** `aem-exammaker-ec2`, instance type `t4g.small`, running in the public subnet with health checks passed.
- **Storage:** encrypted gp3 root EBS volume, 30 GiB, attached as `/dev/xvda`.
- **Administration:** the node is managed and online in Systems Manager Fleet Manager, so SSH is unnecessary.
- **IAM:** the instance role is trusted by EC2 and carries the project runtime/read policies for SQS, Bedrock, SSM, Cognito, and Parameter Store.

![Running EC2 instance](/fcj-workshop-template/images/5.13_1-ec2-instance.png)

*Figure 5.13-1. Running project EC2 instance with public and private addresses.*

The instance is `aem-exammaker-ec2` in `ap-southeast-1`. The console shows the expected `t4g.small` shape, a running state, passed status checks, and the private address used inside the VPC.

![EC2 instance overview](/fcj-workshop-template/images/5.13_2-ec2-instance-overview.png)

*Figure 5.13-2. EC2 instance overview showing the project runtime in a running state.*

## Step 2: Verify EBS and the static network identity

Open the instance **Storage** tab to confirm the encrypted 30 GiB gp3 root volume is attached as `/dev/xvda`. Then open **EC2 → Network & Security → Elastic IPs** and confirm the project Elastic IP remains associated with the instance. These checks prevent accidental loss of the root disk or a change of public address during the demo.

![EBS volume overview](/fcj-workshop-template/images/5.13_3-ebs-volume.png)

*Figure 5.13-3. The project gp3 EBS volume with 30 GiB capacity.*

## Step 3: Verify SSH-free administration

Open **Systems Manager → Fleet Manager → Managed nodes** and confirm that `aem-exammaker-ec2` is online. Use **Session Manager** for administration instead of opening inbound SSH. This keeps port 22 closed and avoids long-lived private keys.

![SSM managed node overview](/fcj-workshop-template/images/5.13_4-ssm-managed-node.png)

*Figure 5.13-4. Systems Manager reports one managed node for the runtime.*

## Step 4: Verify the least-privilege instance profile

In **IAM → Roles**, open `aem-exammaker-ec2-role`. Confirm that its trust relationship is the EC2 service and that the attached policies are limited to the project runtime needs. Do not place secret values in screenshots or commit full ARNs to the Workshop.

The remaining EC2, EBS, Elastic IP, SSM, and IAM screenshots were captured during the AWS verification pass. The runbook source is `docs/aws-o3-ec2-ssm.md`; this page intentionally avoids publishing secret values, credentials, or full ARNs.

{{% notice tip %}}
The important operational result is not only that the instance is running: it is reachable through SSM, uses encrypted storage, has a stable Elastic IP, and does not require an open SSH port.
{{% /notice %}}
