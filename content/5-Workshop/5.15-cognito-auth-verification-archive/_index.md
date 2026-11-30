---
title: "Cognito Authentication & Verification"
weight: 15
chapter: false
pre: " <b> 5.15. </b> "
draft: true
---

This section documents O8: the Cognito foundation used by the browser application and the checks required for an end-to-end login. It covers the user pool, public SPA app client, RBAC groups, and the final callback URL verification.

The evidence separates settings observed in AWS from the browser test. A configured pool and client are necessary, but they do not by themselves prove that the production domain can complete the callback flow.

| Component | Expected result | Verification |
| --- | --- | --- |
| User pool | `exammaker-dev-users` in Singapore | Pool overview |
| App client | Public `exammaker-dev-spa`, no secret | App client settings |
| RBAC | `admin`, `head`, and `teacher` groups | Groups page |
| Browser flow | HTTPS callback returns to the application | Live login test |

## Step 1: Verify the User Pool

Open **Amazon Cognito → User pools**, select `exammaker-dev-users`, and confirm the Singapore region, user count, and feature plan. This pool is the identity store used by the application.

![Cognito user pool](/fcj-workshop-template/images/5.15_1-cognito-user-pool.png)

*Figure 5.15-1. Cognito user-pool overview for the project.*

## Step 2: Verify the role groups

Open **User management → Groups** and confirm the three application roles: `admin`, `head`, and `teacher`. Check the precedence values used by the application when a user belongs to more than one group.

![Cognito groups](/fcj-workshop-template/images/5.15_3-cognito-groups.png)

*Figure 5.15-2. Cognito groups used for application authorization.*

## Step 3: Verify the public app client

Open **Applications → App clients**, select `exammaker-dev-spa`, and confirm that it is a browser-safe public client with no client secret. Check token revocation and the documented access/ID-token and refresh-token lifetimes. A public client must never embed a secret in frontend code.

![Cognito app client](/fcj-workshop-template/images/5.15_2-cognito-app-client.png)

*Figure 5.15-3. The project Cognito app-client inventory.*

## Step 4: Complete the browser verification

Open the application at the final HTTPS domain, sign in with a test user, and verify that Cognito returns to the configured callback path. Then call a protected API endpoint and confirm that an unauthenticated request is rejected while an authenticated request is accepted according to the user's group.

The checked client configuration displayed a localhost callback URL during the evidence pass. Therefore the production-login claim remains conditional until the final HTTPS callback URL is registered and the browser flow is run again. The implementation notes are kept in `docs/runbooks/cognito.md` and the authentication documentation.

## Acceptance checklist

1. The pool and public app client exist in the intended region.
2. The three RBAC groups are present with the expected precedence.
3. No client secret is exposed to the browser.
4. The final HTTPS callback URL is registered and the live login/API test passes.

{{% notice info %}}
The AWS resource configuration is present, but do not claim production end-to-end login until the final HTTPS callback URL is registered and the browser flow has been rerun successfully.
{{% /notice %}}
