---
title : "Amazon Cognito User Pool, SPA PKCE & RBAC Verification"
weight : 7
chapter : false
pre : " <b> 5.7. </b> "
aliases:
  - "/en/5-workshop/5.7-section/"
  - "/en/5-workshop/5.15-section/"
  - "/en/5-workshop/5.3-cognito/"
  - "/en/5-workshop/5.15-cognito-auth-verification/"
---

In this unified authentication section (consolidating Cognito setup and Cognito setup verification), we configure the **Amazon Cognito User Pool** (`exammaker-dev-users`) on the **Essentials** tier (free up to ≤ 10,000 MAU), register a browser-safe **Public Single-Page Application (SPA)** client (`exammaker-dev-spa`) using OAuth 2.0 Authorization Code + PKCE (with no Client Secret), register both `localhost` and production `https://app.<your-domain>/auth/callback/` URLs, and create the 3 RBAC role groups (`admin`, `head`, `teacher`).

---

### 1. Create User Pool & Public SPA Application

#### Step 1: Create the User Pool and SPA App Client

1. Open **Amazon Cognito** in `ap-southeast-1` → select **User pools** → click **Create user pool**.
2. Configure the initial application details:
  * *Application type:* `Single-page application (SPA)` (Public client without a browser-exposed Client Secret).
  * *Name your application (App client):* `exammaker-dev-spa`.
  * *User pool name:* `exammaker-dev-users` (`ESSENTIALS` tier — Free Tier ≤ 10,000 MAU, Domain prefix: `exammaker-dev-<unique-prefix>`).
  * *Options for sign-in identifiers:* select `Email` (`CaseSensitive = false`).

![Create Amazon Cognito User Pool and SPA App Client]({{< relurl "images/workshop-evidence/5.7-cognito/01-create-amazon-cognito-user-pool-and-spa-app-client.png" >}})

#### Step 2: Disable Self-registration & Configure Initial Return URL

1. Under **Configure options**:
  * *Self-registration:* **Unchecked / Disabled** (`AllowAdminCreateUserOnly = true`) — only school administrators can provision teacher accounts, preventing unauthorized public sign-ups from abusing Amazon Bedrock quotas.
  * *Password policy:* minimum length **`10` characters** (requiring uppercase, lowercase, and numbers; temporary password validity `7` days).
  * *Required attributes for sign-up:* select `email`.
  * *Return URL:* enter `http://localhost:3000/auth/callback/` (matching Next.js `trailingSlash: true`).
2. Click **Create user directory** to complete creation.

![Disable Self-registration and configure Return URL]({{< relurl "images/workshop-evidence/5.7-cognito/02-disable-self-registration-and-configure-return-url.png" >}})

---

### 2. Configure Managed Login, PKCE, Scopes & Production Callback URLs

#### Step 1: Register Callback & Sign-out URLs for Localhost and Production HTTPS

1. Navigate to **Applications → App clients → `exammaker-dev-spa` → Login pages tab → Edit**.
2. Register the allowed URLs for both local development (`localhost`) and production (`app.<your-domain>`):
  * *Allowed callback URLs:*
     - `http://localhost:3000/auth/callback/`
     - `https://app.<your-domain>/auth/callback/`
  * *Allowed sign-out URLs:*
     - `http://localhost:3000/`
     - `https://app.<your-domain>/`
  * *Identity providers:* `Cognito user pool`.

![Configure Allowed callback URLs and sign-out URLs]({{< relurl "images/workshop-evidence/5.7-cognito/03-configure-allowed-callback-urls-and-sign-out-urls.png" >}})

#### Step 2: Configure OAuth 2.0 Grant Types, Scopes & Token TTL

1. **OAuth 2.0 grant types:** Enable `Authorization code grant` only (with PKCE; keep legacy Implicit grant disabled).
2. **OpenID Connect scopes (3 scopes):** select `Email`, `OpenID`, and `Profile`.
3. **Token Expiration (TTL) & Security:**
  * *Access Token:* `60 minutes`
  * *ID Token:* `60 minutes`
  * *Refresh Token:* `7 days`
  * *Token revocation:* `Enabled` · *Prevent user existence errors:* `Enabled`
4. Click **Save changes**.

![Configure Authorization code grant PKCE and 3 OIDC scopes]({{< relurl "images/workshop-evidence/5.7-cognito/04-configure-authorization-code-grant-pkce-and-3-oidc-scopes.png" >}})

---

### 3. Create 3 User Role Groups (RBAC)

#### Step 1: Create the First Role Group (`admin`)

1. Inside the `exammaker-dev-users` User Pool, navigate to **User management → Groups → Create group**.
2. Enter the details for the `admin` group (lowercase group names to match the OpenAPI contract):
  * *Group name:* `admin`
  * *Description:* `System administrators (publish, user/catalog management, fallback review)`
  * *Precedence:* `1` (Highest precedence when a user belongs to multiple groups).

![Create admin group with Precedence 1]({{< relurl "images/workshop-evidence/5.7-cognito/05-create-admin-group-with-precedence-1.png" >}})

#### Step 2: Create `head`, `teacher` & Verify All 3 Groups

Repeat the creation flow for the remaining two groups:
- **Group 2 — `head`** (`Precedence = 2`): `Department heads (teacher permissions plus department review)`
- **Group 3 — `teacher`** (`Precedence = 3`): `Teachers (generate AI questions, manage own questions and exams)`

Verify that the **Groups** table displays all 3 role groups in precedence order `1 → 2 → 3`:

![Verify all 3 user role groups admin, head, teacher]({{< relurl "images/workshop-evidence/5.7-cognito/06-verify-all-3-user-role-groups-admin-head-teacher.png" >}})

---

### 4. End-to-End Console Evidence & Acceptance Summary

Before recording **`UserPoolId` (`ap-southeast-1_<POOL_ID>`)** and **`AppClientId` (`<APP_CLIENT_ID>`)** for SSM Parameter Store in **Section 5.8**, verify the final console state across all three views:

| Component | Active AWS Configuration (`ap-southeast-1`) | Verification Status |
| :--- | :--- | :--- |
| **User Pool** | `exammaker-dev-users` (`ap-southeast-1_<POOL_ID>`), `ESSENTIALS` tier, seeded role accounts | Active in Singapore |
| **App Client** | Public SPA `exammaker-dev-spa` (`<APP_CLIENT_ID>`), no Client Secret | PKCE & HTTPS Callback registered |
| **RBAC Groups** | `admin` (`1`), `head` (`2`), `teacher` (`3`) | Matches backend authorization policies |

![Cognito user pool overview]({{< relurl "images/workshop-evidence/5.7-cognito/07-cognito-user-pool-overview.png" >}})

*Figure 5.7-1. Cognito user-pool overview for `exammaker-dev-users` in Singapore.*

![Cognito app client inventory]({{< relurl "images/workshop-evidence/5.7-cognito/08-cognito-app-client-inventory.png" >}})

*Figure 5.7-2. Public SPA App Client `exammaker-dev-spa` configured without a client secret.*

![Cognito RBAC groups overview]({{< relurl "images/workshop-evidence/5.7-cognito/09-cognito-rbac-groups-overview.png" >}})

*Figure 5.7-3. Cognito groups (`admin`, `head`, `teacher`) ordered by precedence `1 → 2 → 3`.*

---

### 5. Verification via AWS CLI

```bash
# Run the project automated verification script
./infra/cognito/verify-cognito.sh

# Inspect User Pool Client OAuth flows, scopes, and Callback URLs via AWS CLI
aws cognito-idp describe-user-pool-client \
  --user-pool-id ap-southeast-1_<POOL_ID> \
  --client-id <APP_CLIENT_ID> \
  --region ap-southeast-1 \
  --query 'UserPoolClient.{Name:ClientName,Flows:AllowedOAuthFlows,Scopes:AllowedOAuthScopes,Callbacks:CallbackURLs}'
```

{{% notice tip %}}
**Security Pillar Design & Troubleshooting Note:**
- Disabling **Self-registration** (`AllowAdminCreateUserOnly = true`) prevents external users from creating accounts and exhausting **Amazon Bedrock** quotas.
- Callback URLs must include the trailing slash (`/auth/callback/`) to match Next.js `trailingSlash: true`; omitting it triggers a Cognito `redirect_mismatch` error.
{{% /notice %}}
