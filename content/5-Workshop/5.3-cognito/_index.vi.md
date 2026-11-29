---
title: "Thiết lập Amazon Cognito"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

Trong phần này, chúng ta cấu hình **Amazon Cognito User Pool** (`exammaker-dev-users`) ở tier **Essentials** (miễn phí tối đa ≤ 10.000 MAU), đăng ký client **Single-page application (SPA)** (`exammaker-dev-spa`) sử dụng OAuth 2.0 Authorization Code + PKCE và tạo 3 nhóm RBAC (`admin`, `head`, `teacher`).

---

### 1. Tạo User Pool và SPA Application

#### Bước 1: Tạo User Pool và SPA App Client

1. Mở **Amazon Cognito** tại `ap-southeast-1` → chọn **User pools** → nhấn **Create user pool**.
2. Cấu hình thông tin ứng dụng ban đầu:

   - *Application type:* `Single-page application (SPA)` (Public client không để lộ Client Secret trên trình duyệt).
   - *Name your application (App client):* `exammaker-dev-spa`.
   - *User pool name:* `exammaker-dev-users` (tier `ESSENTIALS` — Free Tier ≤ 10.000 MAU).
   - *Options for sign-in identifiers:* chọn `Email` (không phân biệt hoa thường).

![Tạo Amazon Cognito User Pool và SPA App Client](/fcj-workshop-template/images/5-Workshop/5.2-Cognito/1.png)

#### Bước 2: Tắt Self-registration và cấu hình Return URL

1. Trong **Configure options**:

   - *Self-registration:* **Bỏ chọn / Disabled** (`AllowAdminCreateUserOnly = true`) — chỉ quản trị viên trường được tạo tài khoản giáo viên, tránh người ngoài đăng ký và làm cạn quota Amazon Bedrock.
   - *Required attributes for sign-up:* chọn `email`.
   - *Return URL:* nhập `http://localhost:3000/auth/callback/` (khớp với Next.js `trailingSlash: true`).

2. Nhấn **Create user directory** để hoàn tất.

![Tắt Self-registration và cấu hình Return URL](/fcj-workshop-template/images/5-Workshop/5.2-Cognito/1.2.png)

---

### 2. Cấu hình Managed Login, PKCE và Scope

#### Bước 1: Cấu hình Callback và Sign-out URL

1. Đi tới **App clients → `exammaker-dev-spa` → tab Login pages → Edit**.
2. Thêm URL được phép cho môi trường local (`localhost`) và production (`app.khaothiai.xyz`):

   - *Allowed callback URLs:*
     - `http://localhost:3000/auth/callback/`
     - `https://app.khaothiai.xyz/auth/callback/`
   - *Allowed sign-out URLs:*
     - `http://localhost:3000/`
     - `https://app.khaothiai.xyz/`
   - *Identity providers:* `Cognito user pool`.

![Cấu hình Allowed callback URLs và sign-out URLs](/fcj-workshop-template/images/5-Workshop/5.2-Cognito/2.png)

#### Bước 2: Cấu hình OAuth 2.0 Grant Types, Scope và thời hạn Token

1. **OAuth 2.0 grant types:** chỉ bật `Authorization code grant` (kèm PKCE; giữ Implicit grant ở trạng thái tắt).
2. **OpenID Connect scopes (3 scope):** chọn `Email`, `OpenID` và `Profile`.
3. **Token Expiration (TTL):**

   - *Access Token:* `60 minutes`
   - *ID Token:* `60 minutes`
   - *Refresh Token:* `7 days`

4. Nhấn **Save changes**.

![Cấu hình Authorization code grant PKCE và 3 OIDC scope](/fcj-workshop-template/images/5-Workshop/5.2-Cognito/2.2.png)

---

### 3. Tạo 3 nhóm Role cho User

#### Bước 1: Tạo nhóm Role đầu tiên (`admin`)

1. Trong User Pool `exammaker-dev-users`, đi tới **User management → Groups → Create group**.
2. Nhập thông tin nhóm `admin` (tên viết thường để khớp OpenAPI contract):

   - *Group name:* `admin`
   - *Description:* `System administrators (publish, user/catalog management, fallback review)`
   - *Precedence:* `1`

![Tạo nhóm admin với Precedence 1](/fcj-workshop-template/images/5-Workshop/5.2-Cognito/3.png)

#### Bước 2: Tạo `head`, `teacher` và kiểm tra cả 3 nhóm

Lặp lại quy trình tạo nhóm cho hai nhóm còn lại:

- **Group 2 — `head`** (`Precedence = 2`): `Department heads (teacher permissions plus department review)`
- **Group 3 — `teacher`** (`Precedence = 3`): `Teachers (generate AI questions, manage own questions and exams)`

Kiểm tra bảng **Groups** hiển thị đủ 3 nhóm theo thứ tự precedence `1 → 2 → 3`:

![Kiểm tra đủ 3 nhóm admin, head, teacher](/fcj-workshop-template/images/5-Workshop/5.2-Cognito/3.2.png)

### 4. Kiểm tra bằng AWS CLI

Chạy lệnh sau để kiểm tra User Pool, SPA App Client (PKCE) và cả 3 nhóm RBAC:

```bash
# Chạy script kiểm tra tự động của dự án
./infra/cognito/verify-cognito.sh

# Hoặc kiểm tra trực tiếp bằng AWS CLI
aws cognito-idp list-user-pools --max-results 10 --region ap-southeast-1
```

{{% notice tip %}}
**Ghi chú về Security Pillar và xử lý lỗi:**

- Tắt **Self-registration** (`AllowAdminCreateUserOnly = true`) giúp ngăn người ngoài tự tạo tài khoản và làm cạn **Amazon Bedrock** quota.
- Callback URL phải có dấu gạch chéo cuối (`/auth/callback/`) để khớp với Next.js `trailingSlash: true`; nếu bỏ dấu này Cognito có thể báo lỗi `redirect_mismatch`.
{{% /notice %}}
