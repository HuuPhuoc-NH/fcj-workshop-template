---
title : "Amazon SNS Alerts & CloudWatch Monitoring Setup"
weight : 11
chapter : false
pre : " <b> 5.11. </b> "
aliases:
  - "/en/5-workshop/5.11-section/"
  - "/en/5-workshop/5.12-cloudwatch-and-sns/"
---

With the infrastructure (**RDS `5.5`**, **SQS `5.6`**, **EC2 & EBS `5.9`**) and application services (**API & Worker `5.10`**) running, we now configure the proactive monitoring and alerting stack per [`docs/runbooks/cloudwatch.md`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/runbooks/cloudwatch.md) (budgeted at **\$1.50/month** or **\$3.00/2 months** in the project specification section 6 for logs, metrics, and alarms): an SNS Topic (`exammaker-dev-alerts`), a 7-day CloudWatch Log Group (`/exammaker/dev/app`) with 4 **Serilog**-aligned Metric Filters, and **10/10 Standard CloudWatch Alarms**.

{{% notice info %}}
**Why Section `5.11` Is Ordered After `5.4 (IAM)`, `5.5 (RDS)`, `5.6 (SQS)`, `5.9 (EC2)`, and `5.10 (CI/CD App)`:**
Application processes on EC2 require `logs:CreateLogStream`, `logs:PutLogEvents`, and `cloudwatch:PutMetricData` permissions from the `aem-exammaker-ec2-role` Instance Profile (**Section 5.4**) to stream logs to `/exammaker/dev/app` and metrics to `ExamMaker/Dev`. In addition, the 10 CloudWatch Alarms bind directly to the `DBInstanceIdentifier` of RDS (`exammaker-dev-pg`), `QueueName` of SQS (`exammaker-dev-ai-jobs` & `dlq`), `InstanceId` / `VolumeId` of EC2 & EBS, and the 4 Custom Metrics extracted from `/exammaker/dev/app`.
{{% /notice %}}

---

### 1. Create SNS Topic & Email Subscription

#### Step 1: Create the `exammaker-dev-alerts` SNS Topic

1. Open **Amazon SNS** in `ap-southeast-1` → select **Topics → Create topic**.
2. Configure:
  * *Type:* `Standard`
  * *Name:* `exammaker-dev-alerts`
  * *Display name:* `ExamMakerAlert` (Max message size: `256` KiB)
3. Click **Create topic**.

![Create Amazon SNS Topic exammaker-dev-alerts]({{< relurl "images/workshop-evidence/5.11-cloudwatch-and-sns/01-create-amazon-sns-topic-exammaker-dev-alerts.png" >}})

#### Step 2: Subscribe Operations Team Emails

1. Inside the `exammaker-dev-alerts` topic, click **Create subscription**.
2. Select **Protocol:** `Email` and enter the operations team email addresses.
3. Click **Confirm subscription** in each confirmation email so the status transitions to `Confirmed`.

![Subscribe engineering emails to the SNS topic]({{< relurl "images/workshop-evidence/5.11-cloudwatch-and-sns/02-subscribe-engineering-emails-to-the-sns-topic.png" >}})

---

### 2. Create 7-Day Log Group, Serilog Log Pipeline from EC2 & 4 Metric Filters

#### Step 1: Create `/exammaker/dev/app` Log Group with 7-Day Retention

1. Open **Amazon CloudWatch → Logs → Log groups → Create log group**.
2. Configure:
  * *Log group name:* `/exammaker/dev/app` (matching SSM parameter `/exammaker/dev/CloudWatch/LogGroupName`)
  * *Retention setting:* `1 week (7 days)` (limits storage duration; actual volume still depends on traffic)
  * *Log class:* `Standard`

![Create CloudWatch Log Group /exammaker/dev/app with 7-day retention]({{< relurl "images/workshop-evidence/5.11-cloudwatch-and-sns/03-create-cloudwatch-log-group-exammaker-dev-app-with-7-day-retention.png" >}})

#### Step 2: Serilog Console Output & CloudWatch Agent Forwarding on EC2

In `ExamMaker.Api/Program.cs` and `ExamMaker.Worker/Program.cs`, both hosts configure **`Serilog.Sinks.Console()`** alongside **`app.UseSerilogRequestLogging()`**:
- **API Layer (`exammaker-api.service`):** Emits request completion lines (`"HTTP {RequestMethod} {RequestPath} responded {StatusCode} in {Elapsed} ms"`) and error/fatal lines prefixed with `[HH:mm:ss ERR]` / `[HH:mm:ss FTL]`.
- **Worker Layer (`exammaker-worker.service`):**
  - `AiJobConsumerService` emits a heartbeat log line every 60 seconds: `"AI worker heartbeat."` (in parallel with direct `cloudwatch:PutMetricData` permission into `ExamMaker/Dev`).
  - `AiJobRecoveryService` logs lease recovery events whenever stuck jobs are reclaimed: `"Recovered AI jobs with expired leases: ..."`.
- **Log forwarding:** configure explicitly using the steps below.

The default units send stdout/stderr to the journal; they do not create `/var/log/exammaker/*.log`. On the demo host with both services installed, add these drop-ins before starting the CloudWatch Agent. This is a deployment procedure, not evidence it has already run. Monitor file growth and configure rotation/reopening or a journal-to-file forwarding strategy for longer operation.

```bash
sudo dnf install -y amazon-cloudwatch-agent
sudo install -d -o exammaker -g exammaker -m 0750 /var/log/exammaker
sudo install -d -m 0755 /etc/systemd/system/exammaker-api.service.d /etc/systemd/system/exammaker-worker.service.d
sudo tee /etc/systemd/system/exammaker-api.service.d/logging.conf >/dev/null <<'UNIT'
[Service]
StandardOutput=append:/var/log/exammaker/api.log
StandardError=append:/var/log/exammaker/api.log
UNIT
sudo tee /etc/systemd/system/exammaker-worker.service.d/logging.conf >/dev/null <<'UNIT'
[Service]
StandardOutput=append:/var/log/exammaker/worker.log
StandardError=append:/var/log/exammaker/worker.log
UNIT
sudo systemctl daemon-reload
sudo systemctl restart exammaker-api exammaker-worker
sudo tee /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json >/dev/null <<'JSON'
{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {"file_path":"/var/log/exammaker/api.log","log_group_name":"/exammaker/dev/app","log_stream_name":"{instance_id}/api"},
          {"file_path":"/var/log/exammaker/worker.log","log_group_name":"/exammaker/dev/app","log_stream_name":"{instance_id}/worker"}
        ]
      }
    }
  }
}
JSON
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json
sudo tail -n 20 /var/log/exammaker/api.log /var/log/exammaker/worker.log
```

#### Step 3: Create 4 Serilog-Aligned Metric Filters Under Namespace `ExamMaker/Dev`

Inside `/exammaker/dev/app`, configure the **4 Metric Filters** (or run [`./infra/cloudwatch/setup-cloudwatch.sh`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/cloudwatch/setup-cloudwatch.sh)) to publish 4 operational metrics into namespace `ExamMaker/Dev` (`Metric value = 1`, `Unit = Count`):

| Metric Filter Name | Filter Pattern (Matching Serilog Console & JSON) | Target Metric (`ExamMaker/Dev`) | Operational Purpose |
| :--- | :--- | :--- | :--- |
| **`exammaker-dev-api-5xx-filter`** | `?"responded 500" ?"responded 501" ?"responded 502" ?"responded 503" ?"responded 504" ?"\"StatusCode\":5"` | `Api5xxCount` | Counts HTTP `5xx` responses logged by `UseSerilogRequestLogging()` |
| **`exammaker-dev-worker-heartbeat-filter`** | `?"AI worker heartbeat" ?"WorkerHeartbeat" ?"worker_heartbeat"` | `WorkerHeartbeat` | Tracks periodic worker liveness from `AiJobConsumerService` (`"AI worker heartbeat."`) |
| **`exammaker-dev-worker-stuck-jobs-filter`** | `?"expired leases" ?"StuckRunningJob" ?"LeaseExpired" ?"stuck_running_job"` | `StuckRunningJobs` | Triggers when `AiJobRecovery` reclaims `Running` jobs with expired leases |
| **`exammaker-dev-worker-errors-filter`** | `?" ERR]" ?" FTL]" ?"[ERR]" ?"[FTL]" ?"\"Level\":\"Error\"" ?"\"Level\":\"Fatal\""` | `WorkerErrorCount` | Counts `[HH:mm:ss ERR]` / `[HH:mm:ss FTL]` error lines from Worker and API |

![Configure CloudWatch Metric Filters in namespace ExamMaker/Dev]({{< relurl "images/workshop-evidence/5.11-cloudwatch-and-sns/04-configure-cloudwatch-metric-filters-in-namespace-exammaker-dev.png" >}})

---

### 3. Configure & Verify 10 CloudWatch Alarms

#### Complete Set of 10/10 Standard CloudWatch Alarms (`Period = 300s`)

All 10 alarms use Standard Resolution (`Period = 300s`) and route notifications to the `exammaker-dev-alerts` SNS Topic:

| # | Alarm Name | Namespace & Dimension | Threshold Condition (`Period = 300s`) | Statistic | Treat Missing Data |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **1** | `exammaker-dev-sqs-dlq-depth` | `AWS/SQS` (`QueueName = exammaker-dev-ai-jobs-dlq`) | `ApproximateNumberOfMessagesVisible > 0` (1 period of 5m) | `Maximum` | `notBreaching` |
| **2** | `exammaker-dev-api-5xx` | `ExamMaker/Dev` | `Api5xxCount >= 5` HTTP 5xx responses over 5 minutes | `Sum` | `notBreaching` |
| **3** | `exammaker-dev-worker-heartbeat` | `ExamMaker/Dev` | `WorkerHeartbeat < 1` over 5 minutes | `Sum` | **`breaching`** |
| **4** | `exammaker-dev-sqs-oldest-msg` | `AWS/SQS` (`QueueName = exammaker-dev-ai-jobs`) | `ApproximateAgeOfOldestMessage > 600` seconds (10 minutes) | `Maximum` | `notBreaching` |
| **5** | `exammaker-dev-worker-stuck-jobs` | `ExamMaker/Dev` | `StuckRunningJobs > 0` stuck jobs past lease timeout | `Maximum` | `notBreaching` |
| **6** | `exammaker-dev-worker-errors` | `ExamMaker/Dev` | `WorkerErrorCount >= 3` errors over 5 minutes | `Sum` | `notBreaching` |
| **7** | `exammaker-dev-ec2-cpu-high` | `AWS/EC2` (`InstanceId = <EC2_INSTANCE_ID>`) | `CPUUtilization > 80%` for 10 minutes (`2 x 5m`) | `Average` | `notBreaching` |
| **8** | `exammaker-dev-ebs-stalled-io` | `AWS/EBS` (`VolumeId = <EBS_VOLUME_ID>`) | `VolumeStalledIOCheck > 0` on the root `gp3` EBS volume | `Maximum` | `notBreaching` |
| **9** | `exammaker-dev-rds-storage-low` | `AWS/RDS` (`DBInstanceIdentifier = exammaker-dev-pg`) | `FreeStorageSpace < 2,147,483,648` bytes (`2 GB`) | `Minimum` | `notBreaching` |
| **10** | `exammaker-dev-rds-connections-high` | `AWS/RDS` (`DBInstanceIdentifier = exammaker-dev-pg`) | `DatabaseConnections > 50` concurrent connections | `Average` | `notBreaching` |

{{% notice info %}}
**Handling `exammaker-dev-worker-heartbeat` During Planned Nighttime EC2 Stops (23:00–07:00):**
- Per the project specification section 10 (*"missing heartbeat → alert"*), `exammaker-dev-worker-heartbeat` defaults to `TreatMissingData = breaching`. When EC2 is stopped at 23:00 under the 16-hour/day operating schedule, CloudWatch sends **only one state-transition email** (`OK → ALARM`) and does not repeat notifications every 5 minutes overnight.
- To suppress even that single state-transition email during planned overnight shutdowns, operators can either:
  1. Temporarily disable the alarm action before stopping EC2 and re-enable it in the morning:
     ```bash
     aws cloudwatch disable-alarm-actions --region ap-southeast-1 --alarm-names exammaker-dev-worker-heartbeat
     # After starting EC2 in the morning (07:00):
     aws cloudwatch enable-alarm-actions --region ap-southeast-1 --alarm-names exammaker-dev-worker-heartbeat
     ```

{{% /notice %}}

![Verify all 10/10 CloudWatch Alarms in OK state]({{< relurl "images/workshop-evidence/5.11-cloudwatch-and-sns/05-verify-all-10-10-cloudwatch-alarms-in-ok-state.png" >}})

---

### 4. Automated 15-Check Verification via AWS CLI

```bash
# Run the idempotent setup script (reconciles Log Group, 4 Metric Filters, SNS & 10 Alarms)
./infra/cloudwatch/setup-cloudwatch.sh

# Run the automated 15-check verification script
./infra/cloudwatch/verify-cloudwatch.sh

# Inspect the 10 CloudWatch Alarms table
aws cloudwatch describe-alarms \
  --alarm-name-prefix exammaker-dev- \
  --region ap-southeast-1 \
  --query 'MetricAlarms[*].{Name:AlarmName,State:StateValue,Metric:MetricName,Threshold:Threshold,MissingData:TreatMissingData}' \
  --output table
```

{{% notice tip %}}
**Operational Excellence & Observability Cost Control:**
- Enforcing **7-day log retention** on `/exammaker/dev/app` and capping alarms at **10/10 Standard Alarms** (`Period = 300s`, `0` High-Resolution Alarms, `0` Composite Alarms) maximizes AWS Free Tier allowances and keeps total CloudWatch costs well within the **\$1.50/month (\$3.00/2 months)** estimate in the project specification.
{{% /notice %}}

**Chosen heartbeat policy:** retain `TreatMissingData=breaching` from the project. Accept a state-transition email when EC2 is intentionally stopped overnight; an unchanged ALARM does not send an email every five minutes. During planned maintenance, temporarily disable alarm actions and re-enable them at startup using the commands above. Do not leave `notBreaching` enabled because it can hide an unexpected missing worker heartbeat. The “10/10 OK” screenshot is historical; retain current alarm history and received email. After configuring forwarding, verify fresh file contents, arriving log streams and the heartbeat metric.

### 5. Bound EC2 log growth

After creating the two log files above, use a dedicated logrotate configuration and hourly check timer. `daily` rotates periodically; `maxsize 10M` is evaluated when the timer runs, not enforced continuously. Retain seven rotations and compress older files. Monitor free EBS space and log rate because a large burst can still fill disk between checks.

```bash
sudo dnf install -y logrotate
sudo chown exammaker:exammaker /var/log/exammaker/api.log /var/log/exammaker/worker.log
sudo install -d -m 0755 /var/lib/logrotate
sudo tee /etc/exammaker/logrotate.conf >/dev/null <<'ROTATE'
/var/log/exammaker/api.log /var/log/exammaker/worker.log {
    daily
    maxsize 10M
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
    su exammaker exammaker
}
ROTATE
sudo tee /etc/systemd/system/exammaker-logrotate.service >/dev/null <<'UNIT'
[Unit]
Description=Rotate AI Exam Maker application logs
[Service]
Type=oneshot
ExecStart=/usr/sbin/logrotate -s /var/lib/logrotate/exammaker.status /etc/exammaker/logrotate.conf
UNIT
sudo tee /etc/systemd/system/exammaker-logrotate.timer >/dev/null <<'UNIT'
[Unit]
Description=Check AI Exam Maker log rotation hourly
[Timer]
OnCalendar=hourly
Persistent=true
[Install]
WantedBy=timers.target
UNIT
sudo logrotate --debug /etc/exammaker/logrotate.conf
sudo systemctl daemon-reload
sudo systemctl enable --now exammaker-logrotate.timer
systemctl list-timers exammaker-logrotate.timer
```

`copytruncate` keeps the systemd file descriptor open but has a race window that can lose some log lines; it is not a lossless audit guarantee. The agent continues reading the active file. For stronger delivery requirements, use journal forwarding or a logging service supporting rotate/reopen. Keeping this configuration under `/etc/exammaker/` avoids duplicate execution by the global logrotate schedule with another state file. Debug checks configuration without rotating.
