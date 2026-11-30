---
title : "IAM Roles, GitHub OIDC & S3 Artifact Buckets Setup"
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
aliases:
  - "/en/5-workshop/5.4-section/"
  - "/en/5-workshop/5.4-iam-and-s3-cd/"
---

In this section, we establish the identity and artifact-storage foundation required before launching compute or CI/CD workflows: the **GitHub OIDC Identity Provider** (`token.actions.githubusercontent.com`), **3 Least-Privilege IAM Roles** (`aem-*`) with zero long-lived access keys on the EC2 runtime or CI/CD pipelines and zero SSH exposure, **2 private S3 Artifact Buckets** (`aem-dev-backend-artifacts-<unique-suffix>` & `aem-dev-frontend-artifacts-<unique-suffix>`), and **Amazon Bedrock** inference profile verification.

{{% notice info %}}
**Why IAM Roles & S3 Buckets Are Provisioned in Section `5.4`:**
The **EC2 instance (`5.9`)** must attach the **`aem-exammaker-ec2-role`** Instance Profile at launch so it can register with **SSM Fleet Manager**, read configuration from **SSM Parameter Store (`5.8`)**, push logs and metrics to **CloudWatch (`5.11`)**, invoke **SQS (`5.6`) / Bedrock**, and pull release packages from these **2 S3 Buckets**.
{{% /notice %}}

---

### 1. Configure GitHub OIDC Identity Provider (Zero Static Access Keys in CI/CD)

To eliminate long-lived AWS Access Keys in GitHub Actions (while initial operator setup uses AWS CloudShell or short-lived administrative CLI sessions), configure **OpenID Connect (OIDC)** federation between GitHub Actions and AWS IAM:

1. Open **AWS IAM → Access management → Identity providers → Add provider**.
2. Enter the standard GitHub Actions OIDC settings:
   * *Provider type:* `OpenID Connect`
   * *Provider URL:* `https://token.actions.githubusercontent.com`
   * *Audience:* `sts.amazonaws.com`
3. Click **Add provider** and confirm `token.actions.githubusercontent.com` is listed:

![Verify GitHub OIDC Identity Provider in AWS IAM]({{< relurl "images/workshop-evidence/5.4-iam-and-s3/01-verify-github-oidc-identity-provider-in-aws-iam.png" >}})

*Figure 5.4-1. IAM Identity Providers showing `token.actions.githubusercontent.com`.*

---

### 2. Configure 3 Least-Privilege IAM Roles (`aem-*`)

Open **AWS IAM → Roles** and filter by prefix `aem-` to create and verify all **3 project IAM Roles**:

1. **`aem-exammaker-ec2-role`** *(Trusted entity: `AWS Service: ec2.amazonaws.com`)*:
   - Attaches AWS managed policy **`AmazonSSMManagedInstanceCore`** for SSH-free administration via **SSM Session Manager & Run Command** (port 22 remains closed).
   - Attaches a scoped inline Least-Privilege policy matching [`infra/iam/exammaker-ec2-policy.example.json`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/iam/exammaker-ec2-policy.example.json):
     - **SQS (`SqsJobQueue`):** grants `sqs:SendMessage`, `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:ChangeMessageVisibility`, and `sqs:GetQueueAttributes` strictly on the main `exammaker-dev-ai-jobs` queue ARN (no purge/delete queue permissions and no direct DLQ access).
     - **Amazon Bedrock (`BedrockInferenceProfileInvocation` & `BedrockFoundationModelViaApprovedProfile`):** grants `bedrock:InvokeModel` strictly on the **2 approved inference profile ARNs** (`Claude Haiku 4.5` for dev and `Claude Sonnet 4.6` for demo), while the foundation-model statement enforces an **`ArnEquals` condition on `bedrock:InferenceProfileArn`** so the role cannot invoke unapproved or more expensive Claude models directly (the project specification section 14).
     - **Amazon Cognito (`CognitoAdminForConfiguredPool`):** explicitly lists required user/group administration actions plus `ListGroups` and `ListUsers`, scoped to the user pool ARN. It does not grant the wildcard `cognito-idp:Admin*`.
     - **SSM Parameter Store (`ReadConfiguredParameters`):** read-only access (`ssm:GetParameter`, `ssm:GetParameters`, `ssm:GetParametersByPath`) under `/exammaker/dev` and `/exammaker/dev/*` (isolated from `/exammaker-ops/dev/*`).
     - **CloudWatch Logs & Metrics (`WriteApplicationLogs` & `PublishApplicationMetrics`):** `logs:CreateLogStream`, `logs:DescribeLogStreams`, `logs:PutLogEvents` on `/exammaker/dev/app` and `cloudwatch:PutMetricData` conditioned on `cloudwatch:namespace == "ExamMaker/Dev"`.
     - **S3 Artifact Read (`ReadBackendReleaseArtifacts`):** `s3:GetObject` on release artifacts for deployment extraction.
2. **`aem-github-backend-deploy-role`** *(Trusted entity: `Web identity: token.actions.githubusercontent.com`)*:
   - Trust Policy locked via **`StringEquals`** to the repository's **immutable subject** claim, branch `refs/heads/main`, and `"token.actions.githubusercontent.com:workflow": "Deploy backend"`.
3. **`aem-github-frontend-deploy-role`** *(Trusted entity: `Web identity: token.actions.githubusercontent.com`)*:
   - Trust Policy locked via **`StringEquals`** to the repository's **immutable subject** claim, branch `refs/heads/main`, and `"token.actions.githubusercontent.com:workflow": "Deploy frontend"`.

#### A. GitHub OIDC Trust Policy JSON Template (Immutable Subject Format & Workflow Claim)

{{% notice warning %}}
**Important Note on GitHub OIDC `sub` Claim (Immutable Subject Format):**
This repository uses GitHub OIDC's **immutable subject** format—the `sub` claim embeds the numeric IDs of both the owner and repository (`repo:<owner>@<owner_id>/<repo>@<repo_id>:ref:refs/heads/main`) rather than plain names alone (`repo:<owner>/<repo>:ref:refs/heads/main`). Leaving the default IAM Console wizard policy unchanged causes GitHub Actions deployments to fail with `Not authorized to perform sts:AssumeRoleWithWebIdentity`.
{{% /notice %}}

Query your repository's exact immutable subject prefix before updating the Trust Policy:

```bash
gh api repos/<owner>/<repo>/actions/oidc/customization/sub --jq .sub_claim_prefix
# Example output: repo:<owner>@<owner_id>/<repo>@<repo_id>
```

Below is the exact Trust Policy template ([`infra/iam/github-actions-oidc-trust-policy.example.json`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/iam/github-actions-oidc-trust-policy.example.json) and [`github-actions-backend-oidc-trust-policy.example.json`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/iam/github-actions-backend-oidc-trust-policy.example.json)) using **`StringEquals`** across all 4 claims (`aud`, `sub`, `workflow`, `ref`). For `aem-github-backend-deploy-role`, set `"token.actions.githubusercontent.com:workflow"` to `"Deploy backend"`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GitHubActionsMainOnly",
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::${AWS_ACCOUNT_ID}:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:<GITHUB_ORG>@<OWNER_ID>/<GITHUB_REPO>@<REPO_ID>:ref:refs/heads/main",
          "token.actions.githubusercontent.com:workflow": "Deploy frontend",
          "token.actions.githubusercontent.com:ref": "refs/heads/main"
        }
      }
    }
  ]
}
```

#### B. Inline Permissions Policy Template for `aem-exammaker-ec2-role` (Enforcing `bedrock:InferenceProfileArn`)

The [`infra/iam/exammaker-ec2-policy.example.json`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/iam/exammaker-ec2-policy.example.json) template separates inference profile invocation from destination foundation model invocation, enforcing `ArnEquals` on `bedrock:InferenceProfileArn`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SqsJobQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:ChangeMessageVisibility",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes",
        "sqs:ReceiveMessage",
        "sqs:SendMessage"
      ],
      "Resource": "${SQS_QUEUE_ARN}"
    },
    {
      "Sid": "BedrockInferenceProfileInvocation",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel"
      ],
      "Resource": [
        "${BEDROCK_HAIKU_INFERENCE_PROFILE_ARN}",
        "${BEDROCK_SONNET_INFERENCE_PROFILE_ARN}"
      ]
    },
    {
      "Sid": "BedrockFoundationModelViaApprovedProfile",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel"
      ],
      "Resource": [
        "arn:aws:bedrock:*::foundation-model/${BEDROCK_HAIKU_FOUNDATION_MODEL_ID}",
        "arn:aws:bedrock:*::foundation-model/${BEDROCK_SONNET_FOUNDATION_MODEL_ID}",
        "arn:aws:bedrock:::foundation-model/${BEDROCK_HAIKU_FOUNDATION_MODEL_ID}",
        "arn:aws:bedrock:::foundation-model/${BEDROCK_SONNET_FOUNDATION_MODEL_ID}"
      ],
      "Condition": {
        "ArnEquals": {
          "bedrock:InferenceProfileArn": [
            "${BEDROCK_HAIKU_INFERENCE_PROFILE_ARN}",
            "${BEDROCK_SONNET_INFERENCE_PROFILE_ARN}"
          ]
        }
      }
    },
    {
      "Sid": "CognitoAdminForConfiguredPool",
      "Effect": "Allow",
      "Action": [
        "cognito-idp:AdminAddUserToGroup",
        "cognito-idp:AdminCreateUser",
        "cognito-idp:AdminDeleteUser",
        "cognito-idp:AdminDisableUser",
        "cognito-idp:AdminEnableUser",
        "cognito-idp:AdminGetUser",
        "cognito-idp:AdminListGroupsForUser",
        "cognito-idp:AdminRemoveUserFromGroup",
        "cognito-idp:AdminUpdateUserAttributes",
        "cognito-idp:AdminUserGlobalSignOut",
        "cognito-idp:ListGroups",
        "cognito-idp:ListUsers"
      ],
      "Resource": "${COGNITO_USER_POOL_ARN}"
    },
    {
      "Sid": "ReadConfiguredParameters",
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters",
        "ssm:GetParametersByPath"
      ],
      "Resource": [
        "${PARAMETER_ARN_PREFIX}",
        "${PARAMETER_ARN_PREFIX}/*"
      ]
    },
    {
      "Sid": "WriteApplicationLogs",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:DescribeLogStreams",
        "logs:PutLogEvents"
      ],
      "Resource": [
        "${CLOUDWATCH_LOG_GROUP_ARN}",
        "${CLOUDWATCH_LOG_GROUP_ARN}:*"
      ]
    },
    {
      "Sid": "PublishApplicationMetrics",
      "Effect": "Allow",
      "Action": "cloudwatch:PutMetricData",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "cloudwatch:namespace": "${CLOUDWATCH_METRIC_NAMESPACE}"
        }
      }
    },
    {
      "Sid": "ReadBackendReleaseArtifacts",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "${BACKEND_ARTIFACTS_OBJECT_ARN}"
    },
    {
      "Sid": "ReadFrontendReleaseArtifacts",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "${FRONTEND_ARTIFACTS_BUCKET_ARN}/frontend/releases/*"
    }
  ]
}
```

#### C. Inline Permissions Policy Template for GitHub OIDC Deploy Roles

The `aem-github-backend-deploy-role` policy ([`infra/iam/github-actions-backend-deploy-policy.example.json`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/iam/github-actions-backend-deploy-policy.example.json)) scopes S3 access to `backend/releases/*` and restricts `ssm:SendCommand` to the EC2 instance tagged `Name=aem-exammaker-ec2`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UploadBackendReleaseArtifacts",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject"
      ],
      "Resource": "${BACKEND_ARTIFACTS_BUCKET_ARN}/backend/releases/*"
    },
    {
      "Sid": "ListBackendReleaseBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "${BACKEND_ARTIFACTS_BUCKET_ARN}",
      "Condition": {
        "StringLike": {
          "s3:prefix": "backend/releases/*"
        }
      }
    },
    {
      "Sid": "ResolveTaggedEc2Instance",
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    },
    {
      "Sid": "SendSsmRunShellScriptToEc2",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ssm:ap-southeast-1::document/AWS-RunShellScript"
      ]
    },
    {
      "Sid": "SendSsmCommandToAppInstanceOnly",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": "arn:aws:ec2:ap-southeast-1:${AWS_ACCOUNT_ID}:instance/*",
      "Condition": {
        "StringEquals": {
          "ssm:resourceTag/Name": "aem-exammaker-ec2"
        }
      }
    },
    {
      "Sid": "PollSsmCommandInvocation",
      "Effect": "Allow",
      "Action": [
        "ssm:GetCommandInvocation",
        "ssm:ListCommandInvocations"
      ],
      "Resource": "*"
    },
    {
      "Sid": "OptionalPreMigrationRdsSnapshot",
      "Effect": "Allow",
      "Action": [
        "rds:CreateDBSnapshot",
        "rds:DescribeDBSnapshots",
        "rds:DescribeDBInstances"
      ],
      "Resource": [
        "${RDS_INSTANCE_ARN}",
        "arn:aws:rds:ap-southeast-1:${AWS_ACCOUNT_ID}:snapshot:exammaker-dev-pre-mig-*"
      ]
    }
  ]
}
```

#### D. Separate frontend deployment-role policy

Attach this policy to `aem-github-frontend-deploy-role`. Substitute the actual `${FRONTEND_ARTIFACTS_BUCKET_ARN}`, `${AWS_REGION}` and `${EC2_INSTANCE_ARN}`. It uploads only to `frontend/releases/*`, invokes the specified document on the intended EC2 instance, and reads command results. EC2 downloads through its own instance-role `s3:GetObject` permission; these are separate roles.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageFrontendObjects",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "${FRONTEND_ARTIFACTS_BUCKET_ARN}/frontend/releases/*"
    },
    {
      "Sid": "SendFrontendDeployCommand",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ssm:${AWS_REGION}::document/AWS-RunShellScript",
        "${EC2_INSTANCE_ARN}"
      ]
    },
    {
      "Sid": "ReadFrontendDeployCommandResult",
      "Effect": "Allow",
      "Action": "ssm:GetCommandInvocation",
      "Resource": "*"
    }
  ]
}
```

![Verify all 3 aem-* IAM Roles in AWS IAM]({{< relurl "images/workshop-evidence/5.4-iam-and-s3/02-verify-all-3-aem-iam-roles-in-aws-iam.png" >}})

*Figure 5.4-2. IAM Roles filtered by `aem-`, showing the EC2 runtime role and both GitHub OIDC deploy roles.*

![Detailed view of the 3 aem-* IAM Roles and their Trusted entities]({{< relurl "images/workshop-evidence/5.4-iam-and-s3/03-detailed-view-of-the-3-aem-iam-roles-and-their-trusted-entities.png" >}})

*Figure 5.4-3. Trusted entities verification (`AWS Service: ec2` and `OIDC token.actions.githubusercontent.com`).*

---

### 3. Create 2 Private S3 Artifact Buckets (Backend & Frontend)

The platform uses 2 private S3 buckets in **`ap-southeast-1`** to store versioned release packages for repeatable deployments and instant rollbacks. Since S3 bucket names are globally unique, replace `<unique-suffix>` with your own identifier:
* **`aem-dev-backend-artifacts-<unique-suffix>`**: Stores `.NET 10 API`, `.NET 10 Worker`, and `EF Core migration bundle` release archives under `backend/releases/*`.
* **`aem-dev-frontend-artifacts-<unique-suffix>`**: Stores packaged `Next.js` static export (`out/`) release archives under `frontend/releases/*`.

#### Step 1: Create the S3 Buckets in `ap-southeast-1`

1. Open **Amazon S3 → Create bucket**.
2. Configure the bucket identity:
   * *AWS Region:* `Asia Pacific (Singapore) ap-southeast-1`
   * *Bucket type:* `General purpose` · **Namespace:** `Global namespace`
   * *Bucket name:* `aem-dev-backend-artifacts-<unique-suffix>` (and repeat for `aem-dev-frontend-artifacts-<unique-suffix>`).

![Create S3 Artifact Bucket for Backend in ap-southeast-1]({{< relurl "images/workshop-evidence/5.4-iam-and-s3/04-create-s3-artifact-bucket-for-backend-in-ap-southeast-1.png" >}})

*Figure 5.4-4. Creating the S3 Artifact Bucket in `ap-southeast-1`.*

#### Step 2: Enforce Block All Public Access, SSE-S3 & 30-Day Lifecycle

* *Object Ownership:* `ACLs disabled (recommended)` (`Bucket owner enforced`).
* *Block Public Access:* Enforce **`Block all public access = Enabled`** (100% private, accessible only via project IAM Roles).
* *Default encryption:* `Server-side encryption with Amazon S3 managed keys (SSE-S3)` (**\$0**).
* *Lifecycle rule:* Automatically expire old build artifacts after **`30 days`** to prevent storage bloat.

![Configure ACLs disabled, Block all public access, and SSE-S3]({{< relurl "images/workshop-evidence/5.4-iam-and-s3/05-configure-acls-disabled-block-all-public-access-and-sse-s3.png" >}})

*Figure 5.4-5. Securing the S3 Bucket with Block all public access and default SSE-S3 encryption.*

#### Step 3: Verify Both Project S3 Artifact Buckets

In **Amazon S3 → General purpose buckets**, confirm that both the backend and frontend artifact buckets are active in `ap-southeast-1`:

![Project S3 buckets showing frontend and backend artifact stores]({{< relurl "images/workshop-evidence/5.4-iam-and-s3/06-project-s3-buckets-showing-frontend-and-backend-artifact-stores.png" >}})

*Figure 5.4-6. S3 bucket inventory showing the frontend and backend artifact buckets in `ap-southeast-1`.*

---

### 4. Enable & Smoke-Test Amazon Bedrock Inference Profiles (`ap-southeast-1`)

Because older in-region Claude 3 / 3.5 foundation models have reached EOL in `ap-southeast-1`, the platform uses 2 **`ACTIVE`** cross-region inference profiles on **Amazon Bedrock**:
- **Dev / Test model:** `global.anthropic.claude-haiku-4-5-20251001-v1:0` (Claude Haiku 4.5 — \$1.00/1M input tokens, \$5.00/1M output tokens, ~\$0.024/job).
- **Demo model:** `global.anthropic.claude-sonnet-4-6` (Claude Sonnet 4.6 — \$3.00/1M input tokens, \$15.00/1M output tokens, ~\$0.072/job).

1. Open **Amazon Bedrock Console (`ap-southeast-1`) → Cross-region inference → Inference profiles** and confirm that both `global.anthropic.claude-haiku-4-5-20251001-v1:0` and `global.anthropic.claude-sonnet-4-6` show status **`Active`** (for first-time Anthropic model usage on an AWS account, submit the one-time Anthropic use-case form in **Model catalog**).
2. Verify `ACTIVE` status and run a live **Bedrock Converse API** smoke test via AWS CLI:

```bash
# 1. Confirm both inference profiles are ACTIVE in ap-southeast-1
aws bedrock list-inference-profiles \
  --region ap-southeast-1 \
  --query "inferenceProfileSummaries[?contains(inferenceProfileId, 'claude-haiku-4-5') || contains(inferenceProfileId, 'claude-sonnet-4-6')].{ProfileId:inferenceProfileId,Status:status,Type:type}" \
  --output table

# 2. Smoke-test the Converse API (matching BedrockConverseClient in AI worker)
aws bedrock-runtime converse \
  --region ap-southeast-1 \
  --model-id global.anthropic.claude-haiku-4-5-20251001-v1:0 \
  --messages '[{"role":"user","content":[{"text":"Reply with the single word: READY"}]}]' \
  --inference-config '{"maxTokens":16,"temperature":0}' \
  --query '{Reply:output.message.content[0].text,StopReason:stopReason,InputTokens:usage.inputTokens,OutputTokens:usage.outputTokens}'
```

Expected response output:

```json
{
  "Reply": "READY",
  "StopReason": "end_turn",
  "InputTokens": 15,
  "OutputTokens": 4
}
```

---

### 5. Verification via AWS CLI

```bash
# Run the automated verification script for IAM Roles & S3 Artifact Bucket (10 checks)
./infra/deploy/verify-backend-cd.sh

# Verify GitHub OIDC Identity Provider
aws iam list-open-id-connect-providers

# List all project IAM Roles with prefix aem-
aws iam list-roles --query 'Roles[?starts_with(RoleName, `aem-`)].RoleName'

# Verify both project S3 Artifact Buckets
aws s3api list-buckets --query 'Buckets[?contains(Name, `aem`) || contains(Name, `exam-maker`)].Name'
```

{{% notice tip %}}
**Zero Long-Lived Credentials on EC2 / CI & Strict Bedrock Cost Enforcement:**
- Both the EC2 runtime host and GitHub Actions pipelines rely exclusively on **short-lived IAM Instance Profile / OIDC tokens**, storing zero static AWS Access Keys on servers or in GitHub Secrets.
- Enforcing `ArnEquals` on `bedrock:InferenceProfileArn` guarantees that the EC2 Worker can only invoke the 2 approved inference profiles budgeted within the \$200 ceiling.
{{% /notice %}}

**Frontend runtime permission:** replace `${FRONTEND_ARTIFACTS_BUCKET_ARN}` with the actual frontend bucket ARN. EC2 needs `s3:GetObject` on `frontend/releases/*` for the archive, checksum and script; backend-only access can cause frontend deployment to fail with `AccessDenied`. The trust policy above uses `StringEquals` and an immutable `sub`; retain the correct `workflow=Deploy frontend` or `Deploy backend` for each role instead of wildcard `StringLike`. Preserve the Bedrock `bedrock:InferenceProfileArn` condition.

[Frontend role policy source](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/iam/github-actions-frontend-deploy-policy.example.json).
