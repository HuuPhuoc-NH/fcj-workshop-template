---
title: "Blog 2: CloudFront Fallback với S3, SSM và EC2"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
aliases:
  - /3-blogs-posted/3.2-blog3/
---

CloudFront thường được dùng để phân phối frontend tĩnh nhanh và ổn định. Tuy nhiên trong môi trường mới, việc tạo distribution có thể bị trì hoãn bởi quyền truy cập, DNS và HTTPS, giới hạn tài khoản hoặc nhu cầu kiểm thử ứng dụng nhanh. Một luồng triển khai thay thế là:

**GitHub Actions → Amazon S3 → AWS Systems Manager → Amazon EC2 → Nginx → người dùng**

S3 lưu các gói release theo từng phiên bản. EC2 tải gói được chọn xuống và phục vụ website qua Nginx; S3 không phải endpoint website cho người dùng.

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog3-fallback-architecture.png" alt="Kiến trúc fallback CloudFront với GitHub Actions, S3, Systems Manager, EC2 và Nginx" style="width: 100%; max-width: 1200px; height: auto;">
<figcaption>Hình 1: Build, lưu artifact và triển khai frontend qua S3, Systems Manager và EC2. HTTPS phải được cấu hình tại public entry point.</figcaption>
</figure>

## 1. Vì sao cần fallback?

CloudFront cung cấp edge caching giúp giảm latency và tải lên origin. Tuy nhiên việc áp dụng có thể bị trì hoãn khi:

- Nhóm chưa thể tạo hoặc cập nhật distribution.
- DNS hoặc chứng chỉ HTTPS chưa sẵn sàng.
- Quyền truy cập giữa CloudFront và S3 origin chưa được cấu hình.
- Cần kiểm thử nhanh trong giới hạn budget hoặc account.

EC2 và Nginx có thể cung cấp tuyến truy cập tạm thời. Frontend vẫn được build tự động, phục vụ qua HTTPS sau khi cấu hình chứng chỉ và rollback nếu release mới thất bại.

## 2. Vai trò của từng thành phần

| Thành phần | Trách nhiệm |
|---|---|
| GitHub Actions | Build frontend và tạo release package. |
| Amazon S3 | Lưu từng artifact release trong bucket private. |
| GitHub OIDC và IAM | Cấp AWS credential tạm thời cho workflow thay vì access key dài hạn. |
| AWS Systems Manager Run Command | Gửi lệnh triển khai đến EC2 mà không mở SSH cho GitHub Actions. |
| EC2 và IAM instance profile | Tải xuống, xác minh, giải nén và kích hoạt release. |
| Nginx | Phục vụ HTML, CSS và JavaScript của release đang active. |
| Symlink `current` | Trỏ đến release đang được phục vụ. |

Người dùng cuối không cần truy cập bucket S3. EC2 chỉ cần quyền đọc prefix artifact cần thiết. Nếu instance nằm trong private subnet, người dùng vẫn cần một public entry point phù hợp như load balancer hoặc reverse proxy. Systems Manager xử lý đường quản trị và triển khai, không phải đường truy cập website công khai.

## 3. Luồng triển khai frontend

- **Bước 1 — Build:** GitHub Actions cài dependency và chạy build để tạo thư mục output tĩnh như `out/`.
- **Bước 2 — Package:** Đóng gói output thành `frontend.tar.gz` và tạo `frontend.tar.gz.sha256`. Checksum giúp EC2 phát hiện file tải xuống không đầy đủ hoặc đã bị thay đổi.
- **Bước 3 — Upload lên S3:** Lưu cả hai file dưới một release ID duy nhất, kết hợp commit SHA, GitHub Run ID và Run Attempt để các lần chạy lại không ghi đè release cũ:

```text
frontend/releases/<release-id>/frontend.tar.gz
frontend/releases/<release-id>/frontend.tar.gz.sha256
```

- **Bước 4 — Gọi Systems Manager:** Workflow nhận quyền tạm thời qua GitHub OIDC rồi dùng Run Command để nhắm đúng EC2 mà không dùng static AWS access key hoặc mở SSH.
- **Bước 5 — Kích hoạt trên EC2:** Script tải cả hai file, chạy `sha256sum -c`, giải nén vào thư mục release mới, cấp quyền đọc cho Nginx, tạo `current.next`, chuyển symlink `current` theo cách atomic, kiểm tra và reload Nginx, sau đó kiểm tra homepage cùng static asset trong `_next/`.

## 4. Vì sao dùng symlink `current`?

Giải nén trực tiếp lên thư mục đang được phục vụ có thể làm lộ frontend chưa hoàn chỉnh trong lúc deploy. Thay vào đó, giữ mỗi phiên bản trong một thư mục riêng:

```text
releases/release-1/
releases/release-2/
releases/release-3/
current -> releases/release-3/
```

Nginx luôn phục vụ từ `current`. Chỉ chuyển symlink sau khi release mới đã tải xuống, được kiểm tra và chuẩn bị xong. Nếu kiểm tra sau khi chuyển thất bại, trỏ `current` về release trước, reload Nginx và kiểm tra lại. Không xóa release hiện đang được `current` trỏ tới.

## 5. Quản lý EC2 bằng Systems Manager và bảo mật với GitHub OIDC

- **Systems Manager:** Gửi lệnh đến EC2 mà không cần SSH key hoặc inbound port 22. Instance cần SSM Agent đang chạy, IAM instance profile phù hợp và outbound HTTPS đến Systems Manager và S3 endpoint; hãy xác nhận instance hiển thị **Online** trong Systems Manager.
- **GitHub OIDC:** Cấp credential AWS tạm thời, giới hạn đúng repository, branch/environment, S3 release prefix và SSM target, loại bỏ AWS access key dài hạn trong GitHub Secrets.

## 6. Lỗi thường gặp và rollback

| Triệu chứng | Cần kiểm tra |
|---|---|
| CSS hoặc JavaScript trả về 404 | `_next/` và các asset khác có nằm trong artifact không, Nginx có trỏ đến `current` không và Nginx có đọc được file không. |
| Checksum mismatch | Tên file `.sha256`, archive và release ID có cùng thuộc một build không. |
| Run Command không kết nối được EC2 | Trạng thái **Online** của instance, SSM Agent, instance profile và endpoint connectivity. |
| `AssumeRoleWithWebIdentity` thất bại | OIDC audience, repository, branch/environment và các điều kiện trong IAM trust policy. |

**Chiến lược rollback:** Nếu deploy lỗi trước khi chuyển symlink, giữ nguyên website hiện tại. Nếu lỗi sau khi chuyển, trỏ `current` về release trước, reload Nginx rồi kiểm tra lại homepage và một static asset.

## 7. Trade-off và checklist trước khi deploy

- **Trade-off so với CloudFront:** Fallback dễ kiểm tra trên EC2, không cần CloudFront distribution, hỗ trợ deploy tự động và rollback rõ ràng mà không cần SSH. Đổi lại, EC2 phải luôn chạy, nhóm phải quản lý Nginx/HTTPS/log và không có edge caching toàn cầu. Nên xem đây là giải pháp tạm thời cho đến khi thêm CloudFront trên cùng pipeline release S3.
- **Checklist trước khi deploy:**
  - S3 bucket là private; EC2 chỉ đọc được artifact prefix cần thiết.
  - GitHub OIDC role giới hạn đúng repository và branch/environment.
  - EC2 hiển thị **Online** trong Systems Manager và Nginx đọc được `current`.
  - Archive và checksum dùng cùng một release ID duy nhất.
  - Smoke test sau deploy kiểm tra homepage và ít nhất một static asset; rollback đã được thử.
  - HTTPS cho người dùng đã được cấu hình và xác minh.

## Kết luận

Khi CloudFront chưa khả dụng, S3, GitHub OIDC, Systems Manager, EC2 và Nginx cung cấp một đường triển khai frontend có kiểm soát, có thể audit, kèm checksum verification và atomic symlink rollback.

## Tài liệu tham khảo và bài đăng cộng đồng

- **AWS Docs:** [Uploading objects to Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html)
- **AWS Docs:** [AWS Systems Manager Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/execute-remote-commands.html)
- **AWS Docs:** [Configure instance permissions for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-instance-permissions.html)
- **AWS Docs:** [Create VPC endpoints for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)
- **GitHub Docs:** [Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- **Bằng chứng đăng cộng đồng:** [AWS Study Group - First Cloud Journey](https://www.facebook.com/groups/awsstudygroupfcj)
