---
title: "Session Policies trong Amazon EKS Pod Identity"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## 1. Tổng quan

Amazon EKS Pod Identity vừa bổ sung tính năng session policies, cho phép thu hẹp quyền IAM một cách linh hoạt và chính xác cho từng pod mà không cần tạo thêm nhiều IAM role riêng biệt. Đây là bước tiến quan trọng giúp áp dụng nguyên tắc least privilege hiệu quả hơn trong môi trường Kubernetes quy mô lớn.

## 2. Các điểm chính

- Session policy là một IAM policy inline được chỉ định khi tạo hoặc cập nhật Pod Identity association.
- Quyền hiệu quả = intersection (giao) giữa permissions của IAM role và session policy; session policy chỉ có thể thu hẹp, không thể mở rộng quyền.
- Giúp tránh tình trạng over-permissioning khi dùng chung một IAM role cho nhiều workload có nhu cầu khác nhau.
- Hỗ trợ cả same-account và cross-account thông qua IAM role chaining.
- Giảm số lượng IAM role cần quản lý, giúp tránh chạm giới hạn IAM quota trong cluster lớn.
- Có thể cấu hình qua AWS Management Console, AWS CLI hoặc AWS SDK khi tạo association giữa Kubernetes ServiceAccount và IAM role.

## 3. Trường hợp sử dụng

Tính năng này đặc biệt hữu ích khi nhiều ứng dụng chạy trên cùng một IAM role nhưng cần giới hạn quyền khác nhau; ví dụ một pod chỉ đọc một S3 bucket cụ thể, còn pod khác chỉ gọi một số API nhất định.

...Hình ảnh...

## 4. Tài liệu tham khảo

...Link...

...Hướng dẫn...
