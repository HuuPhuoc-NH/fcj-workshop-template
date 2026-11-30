---
title : "Kiểm thử, Đo lường & Minh chứng Vận hành"
weight : 13
chapter : false
pre : " <b> 5.13. </b> "
aliases:
  - "/vi/5-workshop/5.13-section/"
  - "/vi/5-workshop/5.13-testing-and-demo/"
  - "/vi/5-workshop/5.14-testing-and-demo/"
slug: "5.13-operational-evidence"
url: "/vi/5-workshop/5.13-operational-evidence/"
---

Phần này phân biệt **bằng chứng đã đối chiếu trên GitHub** với **phép thử AWS cần chạy tại môi trường của nhóm**. Không dùng output minh họa, ngày giờ hoặc trace ID tự tạo làm kết quả thực nghiệm.

## Video demo của nhóm

[▶ Xem video demo AI Exam Maker](https://youtu.be/qy_g-Be9Zm4).

Video do nhóm cung cấp là tài liệu demo bổ sung. Lần chỉnh bài này chưa xem/xác minh được nội dung video, nên không gán timestamp hoặc kết luận mọi phép thử AWS đã đạt. Khi nghiệm thu, đối chiếu các bước đăng nhập, sinh job, duyệt, publish và in PDF trong video; output script AWS và email cảnh báo vẫn cần bằng chứng riêng.

## 1. Bằng chứng CI và deploy đã đối chiếu

Tại commit `27c2ce7`, [CI run ngày 30/11/2026](https://github.com/flwndyy/new-ai-exam-maker/actions/runs/46404183872) hoàn tất thành công. [Log job Backend](https://github.com/flwndyy/new-ai-exam-maker/actions/runs/46404183872/job/141798109901) ghi:

| Test project | Passed | Failed | Skipped |
| --- | ---: | ---: | ---: |
| Application | 293 | 0 | 0 |
| API | 872 | 0 | 0 |
| Infrastructure | 290 | 0 | 0 |
| Tổng của lần chạy này | **1455** | **0** | **0** |

Đây là số test tại run/commit được dẫn, không phải con số cố định của mọi revision. [Deploy frontend](https://github.com/flwndyy/new-ai-exam-maker/actions/runs/46404183945) và [Deploy backend](https://github.com/flwndyy/new-ai-exam-maker/actions/runs/46404183909) ở cùng commit cũng có trạng thái `success`. CI và deploy được trigger riêng khi push vào `main`; không mô tả rằng CI tự chặn hoặc trigger hai workflow deploy.

![Lịch sử thực thi thành công của các workflows CI, Deploy Backend và Deploy Frontend trên GitHub Actions]({{< relurl "images/workshop-evidence/5.13-testing-and-demo/01-github-actions-workflow-run-history-showing-successful-ci-deploy-backend.png" >}})

*Ảnh lịch sử Actions; các link run phía trên là nguồn đối chiếu cho kết quả CI/deploy được nêu. Workflow xanh chưa thay thế kiểm thử đăng nhập và nghiệp vụ trên trình duyệt.*

## 2. Kiểm chứng hạ tầng tại AWS

Từ repository bằng Bash/WSL hoặc CloudShell có AWS CLI, `jq` và quyền phù hợp:

```bash
./infra/cognito/verify-cognito.sh && \
./infra/rds/verify-rds.sh && \
./infra/sqs/verify-sqs.sh && \
./infra/ssm/verify-ssm.sh && \
./infra/cloudwatch/verify-cloudwatch.sh && \
./infra/budgets/verify-budgets.sh && \
./infra/deploy/verify-backend-cd.sh
```

Lưu output gốc, exit code, ngày giờ, commit và môi trường. Tự che định danh/secret trước khi nộp; không giả định script tự che tất cả ID. Giữ đúng số check mà script thực sự in, không thay bằng các tổng mẫu 9/9 hay 19/19. Bộ script này không thay thế kiểm tra VPC/EC2, frontend SSM command hoặc luồng ứng dụng.


## 3. Endpoint và đăng nhập

Trong SSM Session Manager trên EC2:

```bash
curl -i http://127.0.0.1:5000/health
systemctl is-active exammaker-api exammaker-worker
```

Kỳ vọng health trả 200 và hai service active. Health nằm ở Kestrel loopback, không mở qua Nginx. Từ máy ngoài:

```bash
APP_URL="https://app.example.invalid"
curl -sI "$APP_URL/"
curl -i "$APP_URL/api/v1/me"
```

Thay domain bằng địa chỉ thực tế. Kỳ vọng frontend 200, API không token 401, có `WWW-Authenticate: Bearer` và API cache `no-store`. Không gọi `/api/health` hoặc `/api/exams`: route ứng dụng dùng `/api/v1/...`. Ghi lại phản hồi thật; các mã trên là kết quả mong đợi, chưa phải output mới đã chạy.

Đăng nhập bằng test user qua Cognito PKCE, xác nhận callback HTTPS `/auth/callback/`, rồi kiểm tra `/api/v1/me` với access token trả 200 cho user nội bộ active. Kiểm tra thêm tài khoản inactive, quyền teacher/head/admin và đăng xuất. Không đưa token vào ảnh hoặc báo cáo.

## 4. Luồng nghiệp vụ cần quay/chụp

1. Giáo viên chọn môn/khối/chương/dạng câu, gửi yêu cầu sinh năm câu; ghi HTTP 202 và job ID.
2. Theo dõi worker, số câu giữ lại và số câu trùng bị loại. Không giả định luôn lưu đủ năm câu.
3. Giáo viên kiểm tra đáp án/lời giải, đánh dấu đã rà soát và gửi duyệt.
4. Tổ trưởng cùng tổ hoặc admin duyệt; tác giả không được tự duyệt.
5. Tạo phiên bản đề từ câu Approved, gửi duyệt và kiểm tra snapshot; admin xuất bản phiên bản được duyệt.
6. Xuất/in riêng đề học sinh và đáp án; kiểm tra quyền truy cập, KaTeX và ngắt trang.

## 5. Retry, cảnh báo và phục hồi

Kiểm tra 429 khi vượt rate limit mặc định năm yêu cầu/phút/người dùng, trạng thái lỗi khi hết quota và retry/backoff cho lỗi có thể phục hồi. Worker có thể ghi `Failed` rồi xóa message sau lỗi vĩnh viễn/hết lượt thử; không phải mọi job lỗi ba lần đều vào DLQ. Kiểm tra riêng message bị giao lại mà chưa xử lý/xóa, DLQ depth và email SNS.

![Xác nhận 10/10 CloudWatch Alarms ở trạng thái OK]({{< relurl "images/workshop-evidence/5.11-cloudwatch-and-sns/05-verify-all-10-10-cloudwatch-alarms-in-ok-state.png" >}})

*Ảnh alarm lịch sử, không phải kết quả mới cho mọi lần triển khai. Với `breaching`, worker dừng ban đêm có thể tạo một lần chuyển sang ALARM đúng thiết kế. Giữ alarm history, email nhận được và kết quả phục hồi sau khi worker chạy lại.*

![Xác nhận 4 ngưỡng cảnh báo trên exammaker-200usd-budget ở trạng thái Not exceeded]({{< relurl "images/workshop-evidence/5.12-aws-budgets/04-verify-4-budget-alert-thresholds-in-not-exceeded-state.png" >}})

*Ảnh budget lịch sử. Budget chỉ cảnh báo, không tự dừng dịch vụ; kiểm tra thêm Billing và các cost type loại credit/refund.*

## 6. Trạng thái sẵn sàng nộp

| Hạng mục | Bằng chứng hiện có |
| --- | --- |
| CI và hai workflow deploy | Có run URL và commit cụ thể ở mục 1 |
| Bộ script AWS, endpoint HTTP và SNS | Cần output/log thực chạy tại môi trường của nhóm |
| Browser login và luồng nghiệp vụ đầy đủ | Đã có link video nhóm cung cấp ở trên; cần đối chiếu nội dung khi nghiệm thu |

Đã bổ sung link video nhóm cung cấp. Chưa có output AWS mới trong lần chỉnh này để kết luận tất cả kiểm tra hạ tầng đã đạt; bổ sung log thực chạy và kết quả thông báo trước khi đánh dấu các mục đó hoàn tất. Không dùng output minh họa làm kết quả thực nghiệm.
