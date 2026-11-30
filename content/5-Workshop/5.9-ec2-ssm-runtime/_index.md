---
title: "EC2, Encrypted EBS, Elastic IP & SSM Runtime"
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
aliases:
  - "/en/5-workshop/5.9-section/"
---

With the **VPC & `aem-ec2-sg` Security Group (`5.3`)**, **IAM Role `aem-exammaker-ec2-role` (`5.4`)**, and **SSM Parameter Store configuration (`5.8`)** in place, we now provision and verify the **Amazon EC2 application host (`aem-exammaker-ec2`)** powered by an ARM64 Graviton `t4g.small` instance, an encrypted `30 GiB gp3` root EBS volume, a static Elastic IP (`aem-exammaker-eip` — `<ELASTIC_IP>`), and SSH-free administration via **AWS Systems Manager (SSM) Session Manager & Fleet Manager**.

---

### 1. Runtime Specifications in AWS (`ap-southeast-1`)

| Component | Active AWS Configuration | Operational Role & Verification |
| :--- | :--- | :--- |
| **EC2 Instance** | `aem-exammaker-ec2` (`<EC2_INSTANCE_ID>`), `t4g.small` (2 vCPUs, 2 GiB RAM, ARM64), Amazon Linux 2023 | Hosts Nginx, Next.js static frontend, `.NET 10 API`, and `.NET 10 Worker` |
| **Network & Security** | Public Subnet `aem-public-a` (`ap-southeast-1a`, Private IP `10.20.1.x`), Security Group `aem-ec2-sg` | Exposes ports 80/443 only (port 22 closed); connects privately to RDS via `aem-rds-sg` |
| **Root Storage (EBS)** | `<EBS_VOLUME_ID>`, `/dev/xvda`, `30 GiB gp3` (`3,000 IOPS`, `125 MiB/s`), `Encrypted = true` | Protects the runtime disk at rest with KMS encryption at zero performance penalty |
| **Static Network Identity** | Elastic IP `aem-exammaker-eip` (`<ELASTIC_IP>`, `<EIP_ALLOCATION_ID>`) | Preserves a fixed public IPv4 endpoint for `app.<your-domain>` across instance stop/start cycles |
| **Identity & Administration** | Instance Profile `aem-exammaker-ec2-role`, SSM Managed Node `PingStatus = Online` | Enables SSH-free shell access via Session Manager and automated deployments via SSM Run Command |

---

### 2. Launch & Verify the EC2 Runtime (`aem-exammaker-ec2`)

1. Open **EC2 → Instances**, launch (or inspect) **`aem-exammaker-ec2`** in VPC `aem-demo-vpc`, Subnet `aem-public-a` (`ap-southeast-1a`), attached to Security Group `aem-ec2-sg` (from Section 5.3) and IAM Instance Profile `aem-exammaker-ec2-role` (from Section 5.4).
2. Confirm the instance state is **`Running`**, `Status check: 3/3 checks passed`, and the instance type is **`t4g.small`**:

![Running EC2 instance aem-exammaker-ec2]({{< relurl "images/workshop-evidence/5.9-ec2-ssm-runtime/01-running-ec2-instance-aem-exammaker-ec2.png" >}})

*Figure 5.9-1. Project EC2 instance `aem-exammaker-ec2` (`t4g.small`) in a running state with all status checks passed.*

3. In the instance **Details / Overview** pane, verify the Public IPv4 address (`<ELASTIC_IP>`), Private IPv4 address (`10.20.1.x`), Availability Zone (`ap-southeast-1a`), and attached IAM Role:

![EC2 instance overview]({{< relurl "images/workshop-evidence/5.9-ec2-ssm-runtime/02-ec2-instance-overview.png" >}})

*Figure 5.9-2. EC2 overview confirming runtime state and network addresses.*

---

### 3. Verify Encrypted `30 GiB gp3` EBS Storage & Static Elastic IP

#### Step 1: Verify Encrypted `gp3` Root Volume

Under the instance **Storage** tab, confirm that the root device is `/dev/xvda`, the volume type is **`gp3`**, the size is **`30 GiB`** (`3,000 IOPS`, `125 MiB/s`), and **`Encrypted: Yes`** is enabled:

![EBS volume overview]({{< relurl "images/workshop-evidence/5.9-ec2-ssm-runtime/03-ebs-volume-overview.png" >}})

*Figure 5.9-3. Encrypted `30 GiB gp3` root EBS volume attached to the EC2 host.*

#### Step 2: Allocate & Associate Static Elastic IP (`aem-exammaker-eip`)

1. Open **EC2 → Network & Security → Elastic IPs → Allocate Elastic IP address** and tag it **`aem-exammaker-eip`** (`<ELASTIC_IP>`).
2. Select **Actions → Associate Elastic IP address** to bind `aem-exammaker-eip` to `aem-exammaker-ec2`. Using an Elastic IP prevents the HTTPS domain endpoint (`app.<your-domain>` in Section 5.10) from changing if the instance is restarted.

---

### 4. Verify SSH-Free Administration via AWS Systems Manager (SSM)

1. Open **AWS Systems Manager → Node Tools → Fleet Manager** (or **Managed nodes**).
2. Confirm that **`aem-exammaker-ec2`** reports **`Connection status: Online`** with SSM Agent version `3.3.5828.0`.
3. Whenever engineers need shell access to inspect `nginx`, `exammaker-api.service`, or `exammaker-worker.service`, they use **Session Manager** directly in the browser or CLI without opening inbound TCP port 22 or distributing `.pem` private keys.

![SSM managed node overview]({{< relurl "images/workshop-evidence/5.9-ec2-ssm-runtime/04-ssm-managed-node-overview.png" >}})

*Figure 5.9-4. Systems Manager Fleet Manager confirming `aem-exammaker-ec2` is managed and online.*

---

### 5. Verification via AWS CLI

```bash
# Verify EC2 instance state, t4g.small type, Elastic IP, and IAM Instance Profile
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=aem-exammaker-ec2" "Name=instance-state-name,Values=running" \
  --region ap-southeast-1 \
  --query 'Reservations[0].Instances[0].{Id:InstanceId,Type:InstanceType,AZ:Placement.AvailabilityZone,PublicIp:PublicIpAddress,PrivateIp:PrivateIpAddress,Role:IamInstanceProfile.Arn}'

# Verify SSM Managed Node connectivity (PingStatus = Online)
aws ssm describe-instance-information \
  --region ap-southeast-1 \
  --query 'InstanceInformationList[*].{InstanceId:InstanceId,PingStatus:PingStatus,Platform:PlatformName,AgentVersion:AgentVersion}'
```

{{% notice tip %}}
**Cost & Security Pillar Rationale:**
- ARM64 Graviton (`t4g.small`) delivers ~20% better price-performance than comparable x86 instances, comfortably hosting Nginx, the static frontend, `.NET 10 API`, and `.NET 10 Worker` within the \$200 budget.
- Combining **SSM Session Manager**, **encrypted `gp3` storage**, and **IAM Instance Profiles** eliminates the entire SSH port-22 attack surface.
{{% /notice %}}
