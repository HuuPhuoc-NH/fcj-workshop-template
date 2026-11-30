---
title: "Thiết lập Amazon Cognito"
date: 2026-11-29
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
aliases:
  - /5-workshop/5.3-cognito/
  - /vi/5-workshop/5.3-cognito/
  - /5-workshop/5.15-cognito-auth-verification/
  - /vi/5-workshop/5.15-cognito-auth-verification/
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

---

## 5. Kiểm tra xác thực end-to-end

Phần kiểm tra này nối cấu hình Cognito ở trên với ứng dụng trên trình duyệt. Pool và client đã cấu hình là điều kiện cần, nhưng chưa đủ để kết luận domain production đã hoàn tất callback flow.

| Thành phần | Kết quả cần đạt | Cách kiểm tra |
| --- | --- | --- |
| User pool | `exammaker-dev-users` tại Singapore | Pool overview |
| App client | Public `exammaker-dev-spa`, không có secret | App client settings |
| RBAC | Có `admin`, `head`, `teacher` | Groups page |
| Browser flow | HTTPS callback quay về ứng dụng | Live login test |

### Bước 1: Kiểm tra User Pool

Mở **Amazon Cognito → User pools**, chọn `exammaker-dev-users` và xác nhận region Singapore, số user và feature plan.

![Cognito user pool](/fcj-workshop-template/images/5.15_1-cognito-user-pool.png)

*Hình 5.7-1. Tổng quan Cognito user pool của project.*

### Bước 2: Kiểm tra role group

Mở **User management → Groups** và xác nhận ba role của application: `admin`, `head`, `teacher`. Kiểm tra precedence được dùng khi một user thuộc nhiều group.

![Cognito groups](/fcj-workshop-template/images/5.15_3-cognito-groups.png)

*Hình 5.7-2. Các Cognito group dùng cho phân quyền ứng dụng.*

### Bước 3: Kiểm tra public app client

Mở **Applications → App clients**, chọn `exammaker-dev-spa` và xác nhận đây là public client an toàn cho browser, không có client secret. Kiểm tra token revocation và thời hạn access/ID token cùng refresh token theo tài liệu. Public client tuyệt đối không được nhúng secret trong frontend code.

![Cognito app client](/fcj-workshop-template/images/5.15_2-cognito-app-client.png)

*Hình 5.7-3. Danh sách Cognito app client của project.*

### Bước 4: Hoàn tất kiểm tra trên trình duyệt

Mở application bằng domain HTTPS cuối cùng, đăng nhập bằng test user và xác nhận Cognito quay về đúng callback path. Sau đó gọi protected API endpoint để xác nhận request chưa đăng nhập bị từ chối còn request đã đăng nhập được xử lý theo group của user.

Trong phiên lấy bằng chứng, app client vẫn hiển thị callback URL localhost. Vì vậy kết luận đăng nhập production vẫn có điều kiện cho tới khi đăng ký callback URL HTTPS cuối cùng và chạy lại browser flow. Tài liệu implementation nằm trong `docs/runbooks/cognito.md` cùng tài liệu authentication.

### Checklist nghiệm thu

1. Pool và public app client tồn tại đúng region.
2. Ba RBAC group tồn tại với precedence mong muốn.
3. Browser không được expose client secret.
4. Callback URL HTTPS cuối cùng đã đăng ký và live login/API test đạt.

{{% notice info %}}
Cấu hình AWS đã có, nhưng chưa nên kết luận đăng nhập production end-to-end hoàn tất cho tới khi đăng ký callback URL HTTPS cuối cùng và chạy lại browser flow thành công.
{{% /notice %}}
