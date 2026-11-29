---
draft: true
title: "Frontend và phương án fallback"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# Phân phối frontend và phương án deploy fallback

## Đường phân phối ưu tiên

Frontend được build thành các file tĩnh và upload lên S3 release bucket. Khi CloudFront khả dụng cho domain đang dùng, CloudFront đóng vai trò lớp phân phối công khai. Release phải chứa asset ứng dụng và cấu hình cần thiết cho browser client.

## Đường fallback hiện tại

Khi CloudFront chưa khả dụng trên đường deploy hiện tại, GitHub Actions đóng gói release và upload artifact lên S3. Systems Manager gửi command đến EC2. Command tải artifact, giải nén vào thư mục release mới, cập nhật symlink `current` rồi reload Nginx.

Việc giữ các release trong thư mục riêng giúp rollback: release cũ vẫn còn trong khi release mới được kiểm tra.

> **Vị trí chờ ảnh — `5.6-01-frontend-s3-release.png`**  
> Chụp tên artifact release và thời điểm upload trên S3. Không chụp credential hoặc file cấu hình riêng tư.

> **Vị trí chờ ảnh — `5.6-02-ssm-deploy-command.png`**  
> Chụp SSM command thành công, crop output chỉ còn kết quả deploy cần chứng minh.

> **Vị trí chờ ảnh — `5.6-03-frontend-running.png`**  
> Chụp frontend đang chạy và một fingerprinted asset tải thành công.

## Kiểm tra release

Sau deploy, kiểm tra browser tải đúng version, asset tĩnh trả về thành công, Cognito login vẫn hoạt động và API base URL trỏ đúng môi trường. Nếu release lỗi, trỏ `current` về release trước rồi reload Nginx.

## Danh sách bằng chứng cần chụp

- [ ] Artifact có trên S3.
- [ ] SSM command thành công.
- [ ] Frontend mở được từ đường deploy.
- [ ] Release trước vẫn còn để rollback.
- [ ] Không ảnh nào chứa secret hoặc token của môi trường.
