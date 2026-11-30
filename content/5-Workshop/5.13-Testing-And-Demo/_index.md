---
title : "Testing, Validation & Operational Evidence"
weight : 13
chapter : false
pre : " <b> 5.13. </b> "
aliases:
  - "/en/5-workshop/5.13-section/"
  - "/en/5-workshop/5.13-testing-and-demo/"
  - "/en/5-workshop/5.14-testing-and-demo/"
slug: "5.13-operational-evidence"
url: "/en/5-workshop/5.13-operational-evidence/"
---

This page separates **GitHub evidence that was checked** from **AWS checks that must run in the team's environment**. Do not present illustrative output, invented timestamps or trace IDs as measured results.

## Team demonstration video

[▶ Watch the AI Exam Maker demonstration](https://youtu.be/qy_g-Be9Zm4).

The team supplied this demonstration video. Its contents could not be reviewed/verified during this edit, so no timestamps or claim that every AWS check passed are assigned. During acceptance, identify login, job generation, review, publication and PDF printing in the recording; AWS script output and notification delivery still need separate evidence.

## 1. Checked CI and deployment evidence

At commit `27c2ce7`, the [CI run dated 30 November 2026](https://github.com/flwndyy/new-ai-exam-maker/actions/runs/46404183872) completed successfully. The [Backend job log](https://github.com/flwndyy/new-ai-exam-maker/actions/runs/46404183872/job/141798109901) records:

| Test project | Passed | Failed | Skipped |
| --- | ---: | ---: | ---: |
| Application | 293 | 0 | 0 |
| API | 872 | 0 | 0 |
| Infrastructure | 290 | 0 | 0 |
| Total for this run | **1455** | **0** | **0** |

These counts apply to the cited run/commit, not every revision. [Deploy frontend](https://github.com/flwndyy/new-ai-exam-maker/actions/runs/46404183945) and [Deploy backend](https://github.com/flwndyy/new-ai-exam-maker/actions/runs/46404183909) also report `success` at the same commit. CI and deployments trigger independently on pushes to `main`; CI does not automatically gate or trigger these deployment workflows.

![GitHub Actions workflow run history showing successful CI, Deploy Backend, and Deploy Frontend runs]({{< relurl "images/workshop-evidence/5.13-testing-and-demo/01-github-actions-workflow-run-history-showing-successful-ci-deploy-backend.png" >}})

*Historical Actions screenshot; the run links above support the stated CI/deployment results. A green workflow does not replace browser authentication and business workflow tests.*

## 2. Infrastructure verification in AWS

From the repository using Bash/WSL or CloudShell with AWS CLI, `jq` and suitable permissions:

```bash
./infra/cognito/verify-cognito.sh && \
./infra/rds/verify-rds.sh && \
./infra/sqs/verify-sqs.sh && \
./infra/ssm/verify-ssm.sh && \
./infra/cloudwatch/verify-cloudwatch.sh && \
./infra/budgets/verify-budgets.sh && \
./infra/deploy/verify-backend-cd.sh
```

Retain original output, exit codes, timestamp, commit and environment. Redact identifiers/secrets before submission; do not assume the scripts mask all IDs. Preserve actual check totals printed by each script rather than substituting sample 9/9 or 19/19 counts. These scripts do not replace VPC/EC2 checks, the frontend SSM command result or application tests.


## 3. Endpoints and login

Inside an SSM Session Manager session on EC2:

```bash
curl -i http://127.0.0.1:5000/health
systemctl is-active exammaker-api exammaker-worker
```

Expect health HTTP 200 and both services active. Health is on Kestrel loopback and is not exposed through Nginx. From an external machine:

```bash
APP_URL="https://app.example.invalid"
curl -sI "$APP_URL/"
curl -i "$APP_URL/api/v1/me"
```

Substitute the actual domain. Expect frontend 200 and an unauthenticated API 401, `WWW-Authenticate: Bearer` and API cache `no-store`. Do not use `/api/health` or `/api/exams`: application routes use `/api/v1/...`. Retain the actual response; these are expected outcomes, not newly measured output.

Sign in as a test user through Cognito PKCE, verify the HTTPS `/auth/callback/` path, then check `/api/v1/me` with an access token returns 200 for an active internal user. Also test inactive accounts, teacher/head/admin permissions and logout. Do not include tokens in screenshots or reports.

## 4. Business workflow to capture

1. A teacher selects subject/grade/chapter/type and requests five questions; record HTTP 202 and job ID.
2. Track the worker, kept questions and duplicates dropped. Do not assume five questions are always stored.
3. The teacher checks answers/explanations, marks drafts reviewed and submits them.
4. A same-department head or administrator reviews; the author cannot self-approve.
5. Build an exam version from Approved questions, submit and inspect its snapshot; an administrator publishes the approved version.
6. Export/print the student sheet and answer key separately; check permissions, KaTeX and pagination.

## 5. Retry, alerts and recovery

Test 429 beyond the default five requests/minute/user, quota failure states and retry/backoff for recoverable errors. The worker can persist `Failed` and delete a message after permanent failure/exhausted attempts; not every three-attempt failure goes to the DLQ. Separately test messages remaining unprocessed/undeleted across redeliveries, DLQ depth and SNS delivery.

![All 10/10 CloudWatch Alarms in OK state]({{< relurl "images/workshop-evidence/5.11-cloudwatch-and-sns/05-verify-all-10-10-cloudwatch-alarms-in-ok-state.png" >}})

*Historical alarm screenshot, not a new result for every deployment. With `breaching`, stopping the worker overnight can correctly cause an ALARM transition. Retain alarm history, the received email and recovery after restart.*

![All 4 AWS Budgets alert thresholds in Not exceeded state]({{< relurl "images/workshop-evidence/5.12-aws-budgets/04-verify-4-budget-alert-thresholds-in-not-exceeded-state.png" >}})

*Historical budget screenshot. Budgets notify rather than stop services; inspect Billing and the credit/refund cost-type exclusions.*

## 6. Submission readiness

| Item | Available evidence |
| --- | --- |
| CI and both deployment workflows | Specific run URLs and commit in section 1 |
| AWS scripts, HTTP endpoints and SNS | Actual output/logs from the team's environment still required |
| Browser login and complete business workflow | Team-supplied video linked above; verify its coverage during acceptance |

The team-supplied demonstration video is now linked above. No new AWS output was supplied in this edit to establish every infrastructure check passed; retain actual verification logs and notification results before marking those checks complete. Illustrative output is not measured evidence.
