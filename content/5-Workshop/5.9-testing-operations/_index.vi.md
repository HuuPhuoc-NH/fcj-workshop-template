---
draft: true
title: "Kiểm thử, quan sát và rollback"
date: 2026-11-29
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

# Kiểm thử, quan sát và rollback

## Kiểm tra ứng dụng

Kiểm tra frontend công khai, một static asset, Cognito sign-in, một API request đã xác thực và health endpoint. Test AI flow bằng dữ liệu không nhạy cảm và xác nhận frontend nhìn thấy trạng thái job.

> **Vị trí chờ ảnh — `5.9-01-health-and-auth-check.png`**  
> Chụp health check và authenticated check thành công nhưng không để lộ access token.

## CloudWatch và SNS

CloudWatch log phải giúp phân biệt lỗi API, lỗi worker, queue delay và lỗi kết nối database. Metric và alarm nên tập trung vào tín hiệu hữu ích như instance health, worker heartbeat, queue depth và failed request. SNS có thể thông báo khi alarm chuyển sang trạng thái ALARM.

> **Vị trí chờ ảnh — `5.9-02-cloudwatch-alarm.png`**  
> Chụp trạng thái alarm hoặc metric. Crop email và identifier nhạy cảm.

## Kiểm tra sau deploy

Sau mỗi release, kiểm tra workflow result, artifact, version ứng dụng, frontend asset, login, API health và một nghiệp vụ đại diện. Ghi lại thời gian và commit/release identifier để có thể truy vết.

## Rollback

Frontend fallback giữ thư mục release trước. Nếu release mới lỗi, trỏ `current` về release trước rồi reload Nginx. Nếu backend hoặc schema gặp vấn đề, dừng rollout, giữ log và dùng RDS snapshot trước deploy theo quyết định phục hồi của nhóm.

Không ghi rằng rollback đã được test nếu chưa thực sự test an toàn. Có thể chụp danh sách release để làm minh chứng mà không thay đổi production state.

## Danh sách bằng chứng cần chụp

- [ ] GitHub check xanh.
- [ ] Frontend và static asset tải thành công.
- [ ] Cognito và authenticated API check.
- [ ] CloudWatch log/metric/alarm.
- [ ] Danh sách release hoặc rollback nếu đã test an toàn.
