---
title: "Thiết lập Amazon Cognito"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

# Thiết lập Amazon Cognito

Cognito User Pool cung cấp đăng nhập và cấp token. App Client định nghĩa callback URL, sign-out URL, authorization-code flow và OpenID scope mà frontend sử dụng.

Backend kiểm tra issuer, client, expiration và token use, sau đó kiểm tra permission và trạng thái tài khoản trong RDS. Authentication xác định người dùng; authorization quyết định người dùng được phép làm gì.

> **Vị trí chờ ảnh — `5.3-01-user-pool.png`**  
> Chụp User Pool và Region, không chụp password.

> **Vị trí chờ ảnh — `5.3-02-app-client.png`**  
> Chụp callback/sign-out URL và scope, che client secret nếu có.

## Kiểm tra

Đăng nhập bằng test account, mở trang đã xác thực và gọi một API an toàn. Không chụp access token.
