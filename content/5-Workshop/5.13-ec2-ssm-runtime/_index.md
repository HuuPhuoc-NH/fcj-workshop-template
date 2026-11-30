---
title: "EC2, EBS, Elastic IP & SSM Runtime"
weight: 13
chapter: false
pre: " <b> 5.13. </b> "
---

# EC2, EBS, Elastic IP & SSM Runtime

This section records O3: the runtime EC2 instance, its encrypted root EBS volume, the static Elastic IP, SSM Session Manager connectivity, and the instance profile used for least-privilege AWS access.

- **EC2:** `aem-exammaker-ec2`, instance type `t4g.small`, running in the public subnet with health checks passed.
- **Storage:** encrypted gp3 root EBS volume, 30 GiB, attached as `/dev/xvda`.
- **Administration:** the node is managed and online in Systems Manager Fleet Manager, so SSH is unnecessary.
- **IAM:** the instance role is trusted by EC2 and carries the project runtime/read policies for SQS, Bedrock, SSM, Cognito, and Parameter Store.

![Running EC2 instance](/fcj-workshop-template/images/5.13_1-ec2-instance.png)

*Figure 5.13-1. Running project EC2 instance with public and private addresses.*

The remaining EC2, EBS, Elastic IP, SSM, and IAM screenshots were captured during the AWS verification pass. The runbook source is `docs/aws-o3-ec2-ssm.md`; this page intentionally avoids publishing secret values, credentials, or full ARNs.
