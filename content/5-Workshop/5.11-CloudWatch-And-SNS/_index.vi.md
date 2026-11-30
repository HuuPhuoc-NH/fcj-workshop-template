---
title : "Thiết lập Cảnh báo Amazon SNS & Giám sát CloudWatch"
weight : 11
chapter : false
pre : " <b> 5.11. </b> "
aliases:
  - "/vi/5-workshop/5.11-section/"
  - "/vi/5-workshop/5.12-cloudwatch-and-sns/"
---

Sau khi các tài nguyên hạ tầng (**RDS `5.5`**, **SQS `5.6`**, **EC2 & EBS `5.9`**) và ứng dụng (**API & Worker `5.10`**) đã đi vào hoạt động, trong phần này chúng ta thiết lập hệ thống giám sát và cảnh báo chủ động theo [`docs/runbooks/cloudwatch.md`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/docs/runbooks/cloudwatch.md) (dự trù **\$1.50/tháng** hay **\$3.00/2 tháng** trong bảng dự toán đặc tả dự án mục 6 cho log, metric và alarm): gồm SNS Topic `exammaker-dev-alerts`, CloudWatch Log Group `/exammaker/dev/app` lưu 7 ngày kèm 4 Metric Filters khớp định dạng log **Serilog**, và đúng **10/10 Standard CloudWatch Alarms**.

{{% notice info %}}
**Tại sao bước `5.11` đặt sau `5.4 (IAM)`, `5.5 (RDS)`, `5.6 (SQS)`, `5.9 (EC2)` và `5.10 (CI/CD App)`?**
Tiến trình ứng dụng trên EC2 cần quyền `logs:CreateLogStream`, `logs:PutLogEvents` và `cloudwatch:PutMetricData` từ Instance Profile `aem-exammaker-ec2-role` (**Mục 5.4**) để đẩy log vào `/exammaker/dev/app` và metric vào `ExamMaker/Dev`. Đồng thời, bộ 10 CloudWatch Alarms liên kết trực tiếp với `DBInstanceIdentifier` của RDS (`exammaker-dev-pg`), `QueueName` của SQS (`exammaker-dev-ai-jobs` & `dlq`), `InstanceId` / `VolumeId` của EC2 & EBS, cùng 4 Custom Metrics trích xuất từ Log Group `/exammaker/dev/app`.
{{% /notice %}}

---

### 1. Tạo SNS Topic & Email Subscription

#### Bước 1: Tạo SNS Topic `exammaker-dev-alerts`

1. Mở **Amazon SNS** tại region `ap-southeast-1` → chọn **Topics → Create topic**.
2. Cấu hình:
  * *Type:* `Standard`
  * *Name:* `exammaker-dev-alerts`
  * *Display name:* `ExamMakerAlert` (Max message size: `256` KiB)
3. Bấm **Create topic**.

![Tạo Amazon SNS Topic exammaker-dev-alerts]({{< relurl "images/workshop-evidence/5.11-cloudwatch-and-sns/01-create-amazon-sns-topic-exammaker-dev-alerts.png" >}})

#### Bước 2: Đăng ký Email Subscription cho đội kỹ thuật

1. Trong trang chi tiết topic `exammaker-dev-alerts`, chọn **Create subscription**.
2. Chọn **Protocol:** `Email` và nhập địa chỉ email nhận cảnh báo của các thành viên trong nhóm.
3. Mở hộp thư đến và bấm **Confirm subscription** để chuyển trạng thái sang `Confirmed`.

![Đăng ký Email Subscription cho SNS Topic]({{< relurl "images/workshop-evidence/5.11-cloudwatch-and-sns/02-subscribe-engineering-emails-to-the-sns-topic.png" >}})

---

### 2. Tạo Log Group 7 Ngày, Luồng Log Serilog từ EC2 & 4 Metric Filters

#### Bước 1: Tạo CloudWatch Log Group `/exammaker/dev/app` lưu giữ 7 ngày

1. Mở **Amazon CloudWatch → Logs → Log groups → Create log group**.
2. Cấu hình:
  * *Log group name:* `/exammaker/dev/app` (khớp tham số SSM `/exammaker/dev/CloudWatch/LogGroupName`)
  * *Retention setting:* `1 week (7 days)` (giới hạn thời gian lưu; dung lượng vẫn phụ thuộc lưu lượng)
  * *Log class:* `Standard`

![Tạo CloudWatch Log Group /exammaker/dev/app với Retention 7 ngày]({{< relurl "images/workshop-evidence/5.11-cloudwatch-and-sns/03-create-cloudwatch-log-group-exammaker-dev-app-with-7-day-retention.png" >}})

#### Bước 2: Cơ chế Ghi Log Serilog của API/Worker & Chuyển tiếp lên CloudWatch

Trong `ExamMaker.Api/Program.cs` và `ExamMaker.Worker/Program.cs`, ứng dụng cấu hình **`Serilog.Sinks.Console()`** kết hợp middleware **`app.UseSerilogRequestLogging()`**:
- **Tầng API (`exammaker-api.service`):** Ghi log từng HTTP request theo mẫu `"HTTP {RequestMethod} {RequestPath} responded {StatusCode} in {Elapsed} ms"` và các lỗi ngoại lệ với nhãn `[HH:mm:ss ERR]` / `[HH:mm:ss FTL]`.
- **Tầng Worker (`exammaker-worker.service`):**
  - `AiJobConsumerService` phát dòng log nhịp đập định kỳ mỗi 60 giây: `"AI worker heartbeat."` (đồng thời role EC2 cũng được cấp `cloudwatch:PutMetricData` vào namespace `ExamMaker/Dev`).
  - `AiJobRecoveryService` ghi dòng log khi phát hiện và thu hồi job AI bị treo quá thời gian lease: `"Recovered AI jobs with expired leases: ..."`.
- **Chuyển log:** cần cấu hình tường minh theo các bước dưới đây.

Hai unit mặc định gửi stdout/stderr vào journal, chưa tự tạo `/var/log/exammaker/*.log`. Trên host demo đã có hai service, cấu hình drop-in dưới đây trước khi nạp CloudWatch Agent. Đây là hướng dẫn triển khai, chưa phải log chứng minh đã chạy. Theo dõi dung lượng file và cấu hình rotate/reopen hoặc phương án chuyển journal sang file khi vận hành lâu dài.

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

#### Bước 3: Tạo 4 Metric Filters khớp mẫu Serilog vào Namespace `ExamMaker/Dev`

Trong Log Group `/exammaker/dev/app`, cấu hình **4 Metric Filters** (hoặc chạy [`./infra/cloudwatch/setup-cloudwatch.sh`](https://github.com/flwndyy/new-ai-exam-maker/blob/27c2ce71d8734176ac7d836255caf5087e4d9825/infra/cloudwatch/setup-cloudwatch.sh)) để trích xuất 4 chỉ số vận hành vào namespace `ExamMaker/Dev` (`Metric value = 1`, `Unit = Count`):

| Tên Metric Filter | Filter Pattern (khớp Serilog Console & JSON) | Metric Đích (`ExamMaker/Dev`) | Ý nghĩa vận hành |
| :--- | :--- | :--- | :--- |
| **`exammaker-dev-api-5xx-filter`** | `?"responded 500" ?"responded 501" ?"responded 502" ?"responded 503" ?"responded 504" ?"\"StatusCode\":5"` | `Api5xxCount` | Đếm số response HTTP `5xx` từ middleware `UseSerilogRequestLogging()` của API |
| **`exammaker-dev-worker-heartbeat-filter`** | `?"AI worker heartbeat" ?"WorkerHeartbeat" ?"worker_heartbeat"` | `WorkerHeartbeat` | Ghi nhận nhịp sống định kỳ từ log `AiJobConsumerService` (`"AI worker heartbeat."`) |
| **`exammaker-dev-worker-stuck-jobs-filter`** | `?"expired leases" ?"StuckRunningJob" ?"LeaseExpired" ?"stuck_running_job"` | `StuckRunningJobs` | Ghi nhận khi `AiJobRecovery` phát hiện job `Running` quá hạn lease |
| **`exammaker-dev-worker-errors-filter`** | `?" ERR]" ?" FTL]" ?"[ERR]" ?"[FTL]" ?"\"Level\":\"Error\"" ?"\"Level\":\"Fatal\""` | `WorkerErrorCount` | Đếm lỗi `[HH:mm:ss ERR]` / `[HH:mm:ss FTL]` từ Serilog của Worker và API |

![Cấu hình CloudWatch Metric Filters vào namespace ExamMaker/Dev]({{< relurl "images/workshop-evidence/5.11-cloudwatch-and-sns/04-configure-cloudwatch-metric-filters-in-namespace-exammaker-dev.png" >}})

---

### 3. Thiết lập & Kiểm tra 10 CloudWatch Alarms

#### Bộ 10/10 Standard CloudWatch Alarms (`Period = 300s`)

Tất cả 10 cảnh báo đều dùng độ phân giải chuẩn (`Period = 300s`) và gửi thông báo về SNS Topic `exammaker-dev-alerts`:

| STT | Tên Alarm | Namespace & Dimension | Điều kiện Ngưỡng (`Period = 300s`) | Statistic | Treat Missing Data |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **1** | `exammaker-dev-sqs-dlq-depth` | `AWS/SQS` (`QueueName = exammaker-dev-ai-jobs-dlq`) | `ApproximateNumberOfMessagesVisible > 0` (1 kỳ 5 phút) | `Maximum` | `notBreaching` |
| **2** | `exammaker-dev-api-5xx` | `ExamMaker/Dev` | `Api5xxCount >= 5` lỗi HTTP 5xx trong 5 phút | `Sum` | `notBreaching` |
| **3** | `exammaker-dev-worker-heartbeat` | `ExamMaker/Dev` | `WorkerHeartbeat < 1` trong 5 phút | `Sum` | **`breaching`** |
| **4** | `exammaker-dev-sqs-oldest-msg` | `AWS/SQS` (`QueueName = exammaker-dev-ai-jobs`) | `ApproximateAgeOfOldestMessage > 600` giây (10 phút) | `Maximum` | `notBreaching` |
| **5** | `exammaker-dev-worker-stuck-jobs` | `ExamMaker/Dev` | `StuckRunningJobs > 0` job bị treo quá lease | `Maximum` | `notBreaching` |
| **6** | `exammaker-dev-worker-errors` | `ExamMaker/Dev` | `WorkerErrorCount >= 3` lỗi trong 5 phút | `Sum` | `notBreaching` |
| **7** | `exammaker-dev-ec2-cpu-high` | `AWS/EC2` (`InstanceId = <EC2_INSTANCE_ID>`) | `CPUUtilization > 80%` trong 10 phút (`2 x 5m`) | `Average` | `notBreaching` |
| **8** | `exammaker-dev-ebs-stalled-io` | `AWS/EBS` (`VolumeId = <EBS_VOLUME_ID>`) | `VolumeStalledIOCheck > 0` trên ổ EBS gốc `gp3` | `Maximum` | `notBreaching` |
| **9** | `exammaker-dev-rds-storage-low` | `AWS/RDS` (`DBInstanceIdentifier = exammaker-dev-pg`) | `FreeStorageSpace < 2,147,483,648` bytes (`2 GB`) | `Minimum` | `notBreaching` |
| **10** | `exammaker-dev-rds-connections-high` | `AWS/RDS` (`DBInstanceIdentifier = exammaker-dev-pg`) | `DatabaseConnections > 50` kết nối đồng thời | `Average` | `notBreaching` |

{{% notice info %}}
**Giải thích hành vi Alarm `exammaker-dev-worker-heartbeat` khi tắt EC2 ban đêm (23:00–07:00):**
- Theo yêu cầu tại đặc tả dự án mục 10 (*"không có heartbeat → cảnh báo"*), alarm `exammaker-dev-worker-heartbeat` mặc định đặt `TreatMissingData = breaching`. Khi dừng EC2 vào lúc 23:00 theo lịch tiết kiệm chi phí 16 giờ/ngày, CloudWatch chỉ gửi **đúng 1 email duy nhất** tại thời điểm chuyển trạng thái `OK → ALARM` (không gửi lặp lại mỗi 5 phút trong suốt đêm).
- Để không nhận email cảnh báo này khi chủ động tắt máy ban đêm, người vận hành có thể:
  1. Tạm tắt action của alarm trước khi dừng EC2 và bật lại vào buổi sáng:
     ```bash
     aws cloudwatch disable-alarm-actions --region ap-southeast-1 --alarm-names exammaker-dev-worker-heartbeat
     # Sau khi bật lại EC2 vào buổi sáng (07:00):
     aws cloudwatch enable-alarm-actions --region ap-southeast-1 --alarm-names exammaker-dev-worker-heartbeat
     ```

{{% /notice %}}

![Xác nhận 10/10 CloudWatch Alarms ở trạng thái OK]({{< relurl "images/workshop-evidence/5.11-cloudwatch-and-sns/05-verify-all-10-10-cloudwatch-alarms-in-ok-state.png" >}})

---

### 4. Kiểm chứng 15 Tiêu chí bằng AWS CLI

```bash
# Chạy script dựng tự động (đồng bộ Log Group, 4 Metric Filters, SNS & 10 Alarms)
./infra/cloudwatch/setup-cloudwatch.sh

# Chạy script nghiệm thu tự động kiểm tra đủ 15 tiêu chí cấu hình & trần Free Tier
./infra/cloudwatch/verify-cloudwatch.sh

# Kiểm tra bảng trạng thái 10 CloudWatch Alarms
aws cloudwatch describe-alarms \
  --alarm-name-prefix exammaker-dev- \
  --region ap-southeast-1 \
  --query 'MetricAlarms[*].{Name:AlarmName,State:StateValue,Metric:MetricName,Threshold:Threshold,MissingData:TreatMissingData}' \
  --output table
```

{{% notice tip %}}
**Tối ưu Vận hành & Chi phí Giám sát (Operational Excellence & Cost Control):**
- Đặt **Retention = 7 ngày** cho Log Group `/exammaker/dev/app` và khóa cứng **10/10 Standard Alarms** (`Period = 300s`, `0` High-Resolution Alarm, `0` Composite Alarm) giúp tận dụng tối đa hạn mức miễn phí của AWS Free Tier, giữ chi phí CloudWatch nằm gọn trong khoản dự trù **\$1.50/tháng (\$3.00/2 tháng)** của đặc tả dự án.
{{% /notice %}}

**Chính sách heartbeat được chọn:** giữ `TreatMissingData=breaching` theo code dự án. Khi dừng EC2 ban đêm, chấp nhận email khi alarm chuyển từ OK sang ALARM; không gửi lặp mỗi 5 phút nếu trạng thái không đổi. Nếu có lịch bảo trì, có thể tạm tắt alarm actions rồi bật lại khi khởi động, như lệnh bên trên. Không dùng `notBreaching` lâu dài vì sẽ che tình huống worker mất heartbeat ngoài kế hoạch. Ảnh “10/10 OK” là trạng thái tại thời điểm chụp; cần lưu alarm history và email nhận được cho lần kiểm thử hiện tại. Sau khi cấu hình log, kiểm tra file có dữ liệu mới, log stream nhận được và metric heartbeat xuất hiện.

### 5. Giới hạn dung lượng log trên EC2

Sau khi tạo hai file log theo bước trên, dùng cấu hình logrotate riêng và timer kiểm tra mỗi giờ. `daily` xoay định kỳ; `maxsize 10M` được đánh giá khi timer chạy, không phải giới hạn tức thời. Giữ bảy bản xoay, nén bản cũ; theo dõi dung lượng EBS và tốc độ sinh log vì burst lớn vẫn có thể đầy đĩa giữa hai lần kiểm tra.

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

`copytruncate` giữ file descriptor của systemd mở nhưng có một khoảng đua có thể mất vài dòng log; không dùng cách này làm bảo đảm audit không mất dữ liệu. Agent tiếp tục đọc file đang ghi. Khi cần độ tin cậy cao hơn, dùng cơ chế chuyển journal hoặc dịch vụ ghi log có hỗ trợ rotate/reopen. Cấu hình đặt ở `/etc/exammaker/` để tránh bị chạy lại bởi logrotate toàn hệ thống với state khác. Lệnh debug chỉ kiểm cấu hình, chưa thực hiện xoay.
