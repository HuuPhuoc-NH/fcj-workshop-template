---
title: "Amazon Cognito Setup"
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

In this section, we configure the **Amazon Cognito User Pool** (`exammaker-dev-users`) on the **Essentials** tier (free up to ≤ 10,000 MAU), register a browser-based **Single-page application (SPA)** client (`exammaker-dev-spa`) using OAuth 2.0 Authorization Code + PKCE, and create 3 RBAC role groups (`admin`, `head`, `teacher`).

---

### 1. Create User Pool & SPA Application

#### Step 1: Create the User Pool and SPA App Client

1. Open **Amazon Cognito** in `ap-southeast-1` → select **User pools** → click **Create user pool**.
2. Configure the initial application details:

   - *Application type:* `Single-page application (SPA)` (Public client without a browser-exposed Client Secret).
   - *Name your application (App client):* `exammaker-dev-spa`.
   - *User pool name:* `exammaker-dev-users` (`ESSENTIALS` tier — Free Tier ≤ 10,000 MAU).
   - *Options for sign-in identifiers:* select `Email` (case-insensitive).

![Create Amazon Cognito User Pool and SPA App Client](/fcj-workshop-template/images/5-Workshop/5.2-Cognito/1.png)

#### Step 2: Disable Self-registration & Configure Return URL

1. Under **Configure options**:

   - *Self-registration:* **Unchecked / Disabled** (`AllowAdminCreateUserOnly = true`) — only school administrators can provision teacher accounts, preventing unauthorized public sign-ups from abusing Amazon Bedrock quotas.
   - *Required attributes for sign-up:* select `email`.
   - *Return URL:* enter `http://localhost:3000/auth/callback/` (matching Next.js `trailingSlash: true`).

2. Click **Create user directory** to complete creation.

![Disable Self-registration and configure Return URL](/fcj-workshop-template/images/5-Workshop/5.2-Cognito/1.2.png)

---

### 2. Configure Managed Login, PKCE & Scopes

#### Step 1: Configure Callback & Sign-out URLs

1. Navigate to **App clients → `exammaker-dev-spa` → Login pages tab → Edit**.
2. Add the allowed URLs for both local development (`localhost`) and production (`app.khaothiai.xyz`):

   - *Allowed callback URLs:*
     - `http://localhost:3000/auth/callback/`
     - `https://app.khaothiai.xyz/auth/callback/`
   - *Allowed sign-out URLs:*
     - `http://localhost:3000/`
     - `https://app.khaothiai.xyz/`
   - *Identity providers:* `Cognito user pool`.

![Configure Allowed callback URLs and sign-out URLs](/fcj-workshop-template/images/5-Workshop/5.2-Cognito/2.png)

#### Step 2: Configure OAuth 2.0 Grant Types, Scopes & Token TTL

1. **OAuth 2.0 grant types:** Enable `Authorization code grant` only (with PKCE; keep legacy Implicit grant disabled).
2. **OpenID Connect scopes (3 scopes):** select `Email`, `OpenID`, and `Profile`.
3. **Token Expiration (TTL):**

   - *Access Token:* `60 minutes`
   - *ID Token:* `60 minutes`
   - *Refresh Token:* `7 days`

4. Click **Save changes**.

![Configure Authorization code grant PKCE and 3 OIDC scopes](/fcj-workshop-template/images/5-Workshop/5.2-Cognito/2.2.png)

---

### 3. Create 3 User Role Groups

#### Step 1: Create the First Role Group (`admin`)

1. Inside the `exammaker-dev-users` User Pool, navigate to **User management → Groups → Create group**.
2. Enter the details for the `admin` group (lowercase group names to match the OpenAPI contract):

   - *Group name:* `admin`
   - *Description:* `System administrators (publish, user/catalog management, fallback review)`
   - *Precedence:* `1`

![Create admin group with Precedence 1](/fcj-workshop-template/images/5-Workshop/5.2-Cognito/3.png)

#### Step 2: Create `head`, `teacher` & Verify All 3 Groups

Repeat the creation flow for the remaining two groups:

- **Group 2 — `head`** (`Precedence = 2`): `Department heads (teacher permissions plus department review)`
- **Group 3 — `teacher`** (`Precedence = 3`): `Teachers (generate AI questions, manage own questions and exams)`

Verify that the **Groups** table displays all 3 role groups in precedence order `1 → 2 → 3`:

![Verify all 3 user role groups admin, head, teacher](/fcj-workshop-template/images/5-Workshop/5.2-Cognito/3.2.png)

### 4. Verification via AWS CLI

Run the following command to verify the User Pool, SPA App Client (PKCE), and all 3 RBAC groups:

```bash
# Run the project automated verification script
./infra/cognito/verify-cognito.sh

# Or inspect directly via AWS CLI
aws cognito-idp list-user-pools --max-results 10 --region ap-southeast-1
```

{{% notice tip %}}
**Security Pillar Design & Troubleshooting Note:**

- Disabling **Self-registration** (`AllowAdminCreateUserOnly = true`) prevents external users from creating accounts and exhausting **Amazon Bedrock** quotas.
- Callback URLs must include the trailing slash (`/auth/callback/`) to match Next.js `trailingSlash: true`; omitting it triggers a `redirect_mismatch` error.
{{% /notice %}}

---

## 5. End-to-End Authentication Verification

This verification closes the loop between the Cognito configuration above and the browser application. A configured pool and client are necessary, but they do not by themselves prove that the production domain can complete the callback flow.

| Component | Expected result | Verification |
| --- | --- | --- |
| User pool | `exammaker-dev-users` in Singapore | Pool overview |
| App client | Public `exammaker-dev-spa`, no secret | App client settings |
| RBAC | `admin`, `head`, and `teacher` groups | Groups page |
| Browser flow | HTTPS callback returns to the application | Live login test |

### Step 1: Verify the User Pool

Open **Amazon Cognito → User pools**, select `exammaker-dev-users`, and confirm the Singapore region, user count, and feature plan.

![Cognito user pool](/fcj-workshop-template/images/5.15_1-cognito-user-pool.png)

*Figure 5.7-1. Cognito user-pool overview for the project.*

### Step 2: Verify the role groups

Open **User management → Groups** and confirm the three application roles: `admin`, `head`, and `teacher`. Check the precedence values used by the application when a user belongs to more than one group.

![Cognito groups](/fcj-workshop-template/images/5.15_3-cognito-groups.png)

*Figure 5.7-2. Cognito groups used for application authorization.*

### Step 3: Verify the public app client

Open **Applications → App clients**, select `exammaker-dev-spa`, and confirm that it is a browser-safe public client with no client secret. Check token revocation and the documented access/ID-token and refresh-token lifetimes. A public client must never embed a secret in frontend code.

![Cognito app client](/fcj-workshop-template/images/5.15_2-cognito-app-client.png)

*Figure 5.7-3. The project Cognito app-client inventory.*

### Step 4: Complete the browser verification

Open the application at the final HTTPS domain, sign in with a test user, and verify that Cognito returns to the configured callback path. Then call a protected API endpoint and confirm that an unauthenticated request is rejected while an authenticated request is accepted according to the user's group.

The checked client configuration displayed a localhost callback URL during the evidence pass. Therefore the production-login claim remains conditional until the final HTTPS callback URL is registered and the browser flow is run again. The implementation notes are kept in `docs/runbooks/cognito.md` and the authentication documentation.

### Acceptance checklist

1. The pool and public app client exist in the intended region.
2. The three RBAC groups are present with the expected precedence.
3. No client secret is exposed to the browser.
4. The final HTTPS callback URL is registered and the live login/API test passes.

{{% notice info %}}
The AWS resource configuration is present, but do not claim production end-to-end login until the final HTTPS callback URL is registered and the browser flow has been rerun successfully.
{{% /notice %}}
