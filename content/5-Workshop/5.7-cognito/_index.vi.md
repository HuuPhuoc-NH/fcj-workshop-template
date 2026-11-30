---
title : "Thiết lập Định danh Amazon Cognito, SPA PKCE & Phân quyền RBAC"
weight : 7
chapter : false
pre : " <b> 5.7. </b> "
aliases:
  - "/vi/5-workshop/5.7-section/"
  - "/vi/5-workshop/5.15-section/"
  - "/vi/5-workshop/5.3-cognito/"
  - "/vi/5-workshop/5.15-cognito-auth-verification/"
---

Trong phần này (hợp nhất toàn bộ quy trình khởi tạo và nghiệm thu xác thực thiết lập Cognito), chúng ta thiết lập dịch vụ định danh **Amazon Cognito User Pool** (`exammaker-dev-users`) ở phân tầng **Essentials** (miễn phí ≤ 10.000 MAU), cấu hình ứng dụng trình duyệt **Public Single-Page Application (SPA)** (`exammaker-dev-spa`) sử dụng luồng OAuth 2.0 Authorization Code + PKCE (không dùng Client Secret), đăng ký đầy đủ Callback URL cho cả `localhost` và domain sản phẩm `https://app.<your-domain>/auth/callback/`, đồng thời khởi tạo 3 nhóm phân quyền RBAC (`admin`, `head`, `teacher`).

---

### 1. Khởi tạo User Pool & Ứng dụng Public SPA

#### Bước 1: Tạo User Pool và App Client SPA

1. Mở **Amazon Cognito** tại region `ap-southeast-1` → chọn **User pools** → bấm **Create user pool**.
2. Cấu hình thông tin ứng dụng ban đầu:
  * *Application type:* `Single-page application (SPA)` (Public client an toàn cho trình duyệt, không sinh Client Secret).
  * *Name your application (App client):* `exammaker-dev-spa`.
  * *User pool name:* `exammaker-dev-users` (Phân tầng `ESSENTIALS` — Free Tier ≤ 10.000 MAU, Domain prefix: `exammaker-dev-<unique-prefix>`).
  * *Options for sign-in identifiers:* chọn `Email` (không phân biệt chữ hoa/thường — `CaseSensitive = false`).

![Khởi tạo Amazon Cognito User Pool và App Client SPA]({{< relurl "images/workshop-evidence/5.7-cognito/01-create-amazon-cognito-user-pool-and-spa-app-client.png" >}})

#### Bước 2: Tắt Self-registration & Cấu hình Return URL Ban đầu

1. Tại mục **Configure options**:
  * *Self-registration:* **Tắt / Unchecked** (`AllowAdminCreateUserOnly = true`) — chỉ quản trị viên nhà trường mới được cấp tài khoản giáo viên, ngăn người lạ tự đăng ký spam gọi Amazon Bedrock.
  * *Password policy:* độ dài tối thiểu **`10` ký tự** (yêu cầu chữ hoa, chữ thường, chữ số; mật khẩu tạm có hiệu lực `7` ngày).
  * *Required attributes for sign-up:* chọn `email`.
  * *Return URL:* nhập `http://localhost:3000/auth/callback/` (khớp `trailingSlash: true` của Next.js Static Export).
2. Bấm **Create user directory** để hoàn tất khởi tạo.

![Tắt Self-registration và thiết lập Return URL]({{< relurl "images/workshop-evidence/5.7-cognito/02-disable-self-registration-and-configure-return-url.png" >}})

---

### 2. Cấu hình Managed Login, PKCE, Scopes & Callback URLs Production

#### Bước 1: Đăng ký Callback & Sign-out URLs cho Localhost và Production HTTPS

1. Vào **Applications → App clients → `exammaker-dev-spa` → tab Login pages → Edit**.
2. Thiết lập danh sách URL hợp lệ cho cả môi trường phát triển (`localhost`) và tên miền chính thức (`app.<your-domain>`):
  * *Allowed callback URLs:*
     - `http://localhost:3000/auth/callback/`
     - `https://app.<your-domain>/auth/callback/`
  * *Allowed sign-out URLs:*
     - `http://localhost:3000/`
     - `https://app.<your-domain>/`
  * *Identity providers:* `Cognito user pool`.

![Cấu hình Allowed callback URLs và sign-out URLs]({{< relurl "images/workshop-evidence/5.7-cognito/03-configure-allowed-callback-urls-and-sign-out-urls.png" >}})

#### Bước 2: Cấu hình OAuth 2.0 Grant Types, Scopes & Token TTL

1. **OAuth 2.0 grant types:** Chỉ bật `Authorization code grant` (kết hợp PKCE, tắt hoàn toàn Implicit grant kém an toàn).
2. **OpenID Connect scopes (3 scopes):** chọn `Email`, `OpenID`, `Profile`.
3. **Token Expiration (TTL) & Bảo mật:**
  * *Access Token:* `60 phút`
  * *ID Token:* `60 phút`
  * *Refresh Token:* `7 ngày`
  * *Token revocation:* `Enabled` · *Prevent user existence errors:* `Enabled`
4. Bấm **Save changes**.

![Cấu hình Authorization code grant PKCE và 3 OIDC scopes]({{< relurl "images/workshop-evidence/5.7-cognito/04-configure-authorization-code-grant-pkce-and-3-oidc-scopes.png" >}})

---

### 3. Khởi tạo 3 Nhóm Phân quyền Người dùng (RBAC Groups)

#### Bước 1: Tạo nhóm phân quyền đầu tiên (`admin`)

1. Trong User Pool `exammaker-dev-users`, vào menu trái **User management → Groups → Create group**.
2. Nhập thông tin cho nhóm `admin` (tên nhóm viết thường hoàn toàn để khớp OpenAPI contract):
  * *Group name:* `admin`
  * *Description:* `System administrators (publish, user/catalog management, fallback review)` *(Quản trị viên hệ thống: công bố, quản lý người dùng & danh mục)*
  * *Precedence:* `1` (Độ ưu tiên cao nhất khi người dùng thuộc nhiều nhóm).

![Khởi tạo nhóm phân quyền admin với Precedence 1]({{< relurl "images/workshop-evidence/5.7-cognito/05-create-admin-group-with-precedence-1.png" >}})

#### Bước 2: Tạo tiếp `head`, `teacher` & Kiểm tra danh sách 3 Groups

Lặp lại thao tác tạo 2 nhóm còn lại:
- **Group 2 — `head`** (`Precedence = 2`): `Department heads (teacher permissions plus department review)` *(Tổ trưởng bộ môn: quyền giáo viên kèm duyệt đề thi)*
- **Group 3 — `teacher`** (`Precedence = 3`): `Teachers (generate AI questions, manage own questions and exams)` *(Giáo viên: sinh câu hỏi AI, quản lý câu hỏi & đề thi cá nhân)*

Sau khi hoàn tất, kiểm tra bảng **Groups** hiển thị đầy đủ 3 nhóm theo đúng thứ tự ưu tiên `1 → 2 → 3`:

![Kiểm tra danh sách 3 nhóm phân quyền admin, head, teacher]({{< relurl "images/workshop-evidence/5.7-cognito/06-verify-all-3-user-role-groups-admin-head-teacher.png" >}})

---

### 4. Nghiệm thu Tổng thể Cấu hình Cognito trên AWS Console

Trước khi ghi nhận **`UserPoolId` (`ap-southeast-1_<POOL_ID>`)** và **`AppClientId` (`<APP_CLIENT_ID>`)** để nạp vào SSM Parameter Store ở **Mục 5.8**, thực hiện kiểm tra đối chiếu 3 màn hình tổng quan sau:

| Thành phần | Kết quả cấu hình trên AWS (`ap-southeast-1`) | Trạng thái nghiệm thu |
| :--- | :--- | :--- |
| **User Pool** | `exammaker-dev-users` (`ap-southeast-1_<POOL_ID>`), Tier `ESSENTIALS`, tài khoản mẫu theo vai trò | Đã kích hoạt tại Singapore |
| **App Client** | Public SPA `exammaker-dev-spa` (`<APP_CLIENT_ID>`), không có Client Secret | Đã bật PKCE & Callback HTTPS |
| **RBAC Groups** | `admin` (`1`), `head` (`2`), `teacher` (`3`) | Khớp 100% với phân quyền API |

![Tổng quan Cognito User Pool exammaker-dev-users]({{< relurl "images/workshop-evidence/5.7-cognito/07-cognito-user-pool-overview.png" >}})

*Hình 5.7-1. Tổng quan Cognito User Pool `exammaker-dev-users` tại region Singapore.*

![Danh sách Cognito App Client exammaker-dev-spa]({{< relurl "images/workshop-evidence/5.7-cognito/08-cognito-app-client-inventory.png" >}})

*Hình 5.7-2. App Client `exammaker-dev-spa` được cấu hình dạng Public SPA không dùng Client Secret.*

![Tổng quan 3 nhóm phân quyền RBAC trên Cognito]({{< relurl "images/workshop-evidence/5.7-cognito/09-cognito-rbac-groups-overview.png" >}})

*Hình 5.7-3. Ba nhóm phân quyền `admin`, `head`, `teacher` với Precedence `1 → 2 → 3`.*

---

### 5. Kiểm chứng bằng AWS CLI

```bash
# Chạy script nghiệm thu tự động của dự án
./infra/cognito/verify-cognito.sh

# Kiểm tra chi tiết User Pool và App Client trên AWS
aws cognito-idp describe-user-pool-client \
  --user-pool-id ap-southeast-1_<POOL_ID> \
  --client-id <APP_CLIENT_ID> \
  --region ap-southeast-1 \
  --query 'UserPoolClient.{Name:ClientName,Flows:AllowedOAuthFlows,Scopes:AllowedOAuthScopes,Callbacks:CallbackURLs}'
```

{{% notice tip %}}
**Thiết kế Bảo mật (Security Pillar) & Lưu ý tránh lỗi:**
- Việc tắt **Self-registration** (`AllowAdminCreateUserOnly = true`) ngăn người lạ từ Internet tự tạo tài khoản và gọi spam làm cạn quota **Amazon Bedrock**.
- Callback URL bắt buộc có dấu `/` ở cuối (`/auth/callback/`) để khớp cấu hình `trailingSlash: true` của Next.js Static Export; nếu thiếu dấu `/` Cognito sẽ trả về lỗi `redirect_mismatch`.
{{% /notice %}}
