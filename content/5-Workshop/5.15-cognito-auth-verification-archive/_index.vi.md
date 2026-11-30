---
title: "Xác thực và kiểm tra Cognito"
weight: 15
chapter: false
pre: " <b> 5.15. </b> "
draft: true
---

Phần này ghi lại O8: nền tảng Cognito của browser application và các bước cần thiết để kiểm tra đăng nhập end-to-end. Nội dung bao gồm user pool, public SPA app client, RBAC group và callback URL cuối cùng.

Phần bằng chứng tách setting quan sát được trong AWS khỏi browser test. Pool và client đã cấu hình là điều kiện cần, nhưng chưa đủ để kết luận domain production đã hoàn tất callback flow.

| Thành phần | Kết quả cần đạt | Cách kiểm tra |
| --- | --- | --- |
| User pool | `exammaker-dev-users` tại Singapore | Pool overview |
| App client | Public `exammaker-dev-spa`, không có secret | App client settings |
| RBAC | Có `admin`, `head`, `teacher` | Groups page |
| Browser flow | HTTPS callback quay về ứng dụng | Live login test |

## Bước 1: Kiểm tra User Pool

Mở **Amazon Cognito → User pools**, chọn `exammaker-dev-users` và xác nhận region Singapore, số user và feature plan. Đây là identity store mà application sử dụng.

![Cognito user pool](/fcj-workshop-template/images/5.15_1-cognito-user-pool.png)

*Hình 5.15-1. Tổng quan Cognito user pool của project.*

## Bước 2: Kiểm tra role group

Mở **User management → Groups** và xác nhận ba role của application: `admin`, `head`, `teacher`. Kiểm tra precedence được dùng khi một user thuộc nhiều group.

![Cognito groups](/fcj-workshop-template/images/5.15_3-cognito-groups.png)

*Hình 5.15-2. Các Cognito group dùng cho phân quyền ứng dụng.*

## Bước 3: Kiểm tra public app client

Mở **Applications → App clients**, chọn `exammaker-dev-spa` và xác nhận đây là public client an toàn cho browser, không có client secret. Kiểm tra token revocation và thời hạn access/ID token cùng refresh token theo tài liệu. Public client tuyệt đối không được nhúng secret trong frontend code.

![Cognito app client](/fcj-workshop-template/images/5.15_2-cognito-app-client.png)

*Hình 5.15-3. Danh sách Cognito app client của project.*

## Bước 4: Hoàn tất kiểm tra trên trình duyệt

Mở application bằng domain HTTPS cuối cùng, đăng nhập bằng test user và xác nhận Cognito quay về đúng callback path. Sau đó gọi protected API endpoint để xác nhận request chưa đăng nhập bị từ chối còn request đã đăng nhập được xử lý theo group của user.

Trong phiên lấy bằng chứng, app client vẫn hiển thị callback URL localhost. Vì vậy kết luận đăng nhập production vẫn có điều kiện cho tới khi đăng ký callback URL HTTPS cuối cùng và chạy lại browser flow. Tài liệu implementation nằm trong `docs/runbooks/cognito.md` cùng tài liệu authentication.

## Checklist nghiệm thu

1. Pool và public app client tồn tại đúng region.
2. Ba RBAC group tồn tại với precedence mong muốn.
3. Browser không được expose client secret.
4. Callback URL HTTPS cuối cùng đã đăng ký và live login/API test đạt.

{{% notice info %}}
Cấu hình AWS đã có, nhưng chưa nên kết luận đăng nhập production end-to-end hoàn tất cho tới khi đăng ký callback URL HTTPS cuối cùng và chạy lại browser flow thành công.
{{% /notice %}}
