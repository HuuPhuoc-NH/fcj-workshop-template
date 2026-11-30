---
title: "Xác thực và kiểm tra Cognito"
weight: 16
chapter: false
pre: " <b> 5.16. </b> "
---

Phần này ghi lại O8. Nền tảng xác thực sử dụng Cognito User Pool `exammaker-dev-users`, public app client `exammaker-dev-spa` và các group `admin`, `head`, `teacher`.

Việc xác minh được chia thành nơi lưu identity, app client cho trình duyệt và phân quyền theo role. Như vậy có thể phân biệt setting quan sát được trong AWS với bước end-to-end cần chạy lại sau khi chốt callback URL.

## Bước 1: Kiểm tra User Pool

- **User Pool:** một pool tại Singapore với user của project và feature plan Essentials.
- **App client:** public client không có client secret, bật token revocation, access/ID token 60 phút và refresh token 7 ngày.
- **RBAC group:** có ba group và precedence tương ứng cho việc phân quyền trong ứng dụng.

Trong **Amazon Cognito → User pools**, mở `exammaker-dev-users` và xác nhận region Singapore, số user và feature plan. Sau đó mở **Groups** để kiểm tra `admin`, `head`, `teacher` cùng precedence mong muốn.

![Cognito user pool](/fcj-workshop-template/images/5.16_1-cognito-user-pool.png)

*Hình 5.16-1. Danh sách Cognito user pool của project.*

![Cognito groups](/fcj-workshop-template/images/5.16_3-cognito-groups.png)

*Hình 5.16-2. Các group Cognito dùng cho phân quyền ứng dụng.*

## Bước 2: Kiểm tra public app client

Mở app client `exammaker-dev-spa` và xác nhận không có client secret, token revocation đã bật, thời hạn access/ID token và refresh token đúng tài liệu. Browser client public không được chứa secret nhúng.

![Cognito app client](/fcj-workshop-template/images/5.16_2-cognito-app-client.png)

*Hình 5.16-3. Cấu hình Cognito public app client.*

## Bước 3: Hoàn tất kiểm tra trên trình duyệt
- **Lưu ý kiểm tra:** cấu hình client được kiểm tra vẫn hiển thị callback URL localhost. Trước khi kết luận đăng nhập end-to-end production hoàn tất, cần xác nhận callback URL HTTPS cuối cùng đã được đăng ký rồi chạy lại bài test đăng nhập trên trình duyệt.

Tài liệu implementation và xác minh nằm trong `docs/runbooks/cognito.md` cùng các tài liệu authentication. Trang này ghi đúng trạng thái quan sát được, không phóng đại mức độ sẵn sàng production.

{{% notice info %}}
Cấu hình AWS đã có, nhưng kết luận đăng nhập production end-to-end vẫn có điều kiện cho tới khi đăng ký callback URL HTTPS cuối cùng và chạy lại luồng đăng nhập trên trình duyệt.
{{% /notice %}}
