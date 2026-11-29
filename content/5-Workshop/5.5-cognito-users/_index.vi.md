---
draft: true
title: "Cognito và quản lý người dùng"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

# Amazon Cognito và quản lý người dùng

## Luồng xác thực

Frontend chuyển người dùng đến Cognito managed login page. Sau khi đăng nhập, Cognito trả token về callback URL đã cấu hình. Frontend quản lý session theo cách triển khai của ứng dụng và gửi access token khi gọi API.

> **Vị trí chờ ảnh — `5.5-01-user-pool-overview.png`**  
> Chụp User Pool có tên pool và Region. Không chụp password hoặc user attribute không cần thiết.

## Cấu hình App Client

App Client định nghĩa các thiết lập OAuth của frontend: callback URL, sign-out URL, identity provider, authorization code grant và OpenID scope. Callback URL phải khớp chính xác với route frontend đang deploy.

> **Vị trí chờ ảnh — `5.5-02-app-client-login-pages.png`**  
> Chụp cấu hình login page của App Client. Che client secret nếu có; browser client công khai không nên để lộ secret.

## Phân quyền sau khi xác thực

Authentication chứng minh người dùng là ai. Authorization quyết định người dùng được làm gì. API kiểm tra issuer, client, expiration và token use, sau đó đọc quyền ứng dụng thực tế và trạng thái tài khoản từ RDS. Nhờ vậy quản trị viên có thể thay đổi quyền mà không chỉ dựa vào token cũ.

## Bằng chứng quản lý người dùng an toàn

Dùng test account hoặc crop một phần danh sách user. Không chụp password, temporary password, recovery code hoặc dữ liệu cá nhân không cần để chứng minh bước.

## Danh sách bằng chứng cần chụp

- [ ] User Pool overview.
- [ ] Callback URL và sign-out URL của App Client.
- [ ] Đăng nhập thành công và mở được trang ứng dụng đã xác thực.
- [ ] Phân biệt rõ authentication và authorization ở backend.
- [ ] Không ảnh nào có password, client secret, token hoặc recovery code.
