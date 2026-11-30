---
title: "Xác thực và kiểm tra Cognito"
weight: 16
chapter: false
pre: " <b> 5.16. </b> "
---

# Xác thực và kiểm tra Cognito

Phần này ghi lại O8. Nền tảng xác thực sử dụng Cognito User Pool `exammaker-dev-users`, public app client `exammaker-dev-spa` và các group `admin`, `head`, `teacher`.

- **User Pool:** một pool tại Singapore với user của project và feature plan Essentials.
- **App client:** public client không có client secret, bật token revocation, access/ID token 60 phút và refresh token 7 ngày.
- **RBAC group:** có ba group và precedence tương ứng cho việc phân quyền trong ứng dụng.
- **Lưu ý kiểm tra:** cấu hình client được kiểm tra vẫn hiển thị callback URL localhost. Trước khi kết luận đăng nhập end-to-end production hoàn tất, cần xác nhận callback URL HTTPS cuối cùng đã được đăng ký rồi chạy lại bài test đăng nhập trên trình duyệt.

Tài liệu implementation và xác minh nằm trong `docs/runbooks/cognito.md` cùng các tài liệu authentication. Trang này ghi đúng trạng thái quan sát được, không phóng đại mức độ sẵn sàng production.
