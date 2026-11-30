---
title: "Cognito Authentication & Verification"
weight: 16
chapter: false
pre: " <b> 5.16. </b> "
---

This section documents O8. The deployed authentication foundation uses the `exammaker-dev-users` Cognito User Pool, the `exammaker-dev-spa` public app client, and role groups for `admin`, `head`, and `teacher`.

The verification is split into identity storage, the browser app client, and role-based authorization. This makes it clear which settings were observed in AWS and which end-to-end check still needs to be repeated after the final callback URL is confirmed.

## Step 1: Verify the User Pool

- **User Pool:** one Singapore-region pool with the project users and Essentials feature plan.
- **App client:** public client with no client secret, token revocation enabled, 60-minute access/ID tokens, and a 7-day refresh token.
- **RBAC groups:** three groups are present and ordered by precedence for application authorization.

In **Amazon Cognito → User pools**, open `exammaker-dev-users` and confirm the Singapore region, user count, and feature plan. Then open **Groups** and verify `admin`, `head`, and `teacher` are present with the intended precedence.

![Cognito user pool](/fcj-workshop-template/images/5.16_1-cognito-user-pool.png)

*Figure 5.16-1. Cognito user pool inventory for the project.*

![Cognito groups](/fcj-workshop-template/images/5.16_3-cognito-groups.png)

*Figure 5.16-2. Cognito role groups used for application authorization.*

## Step 2: Verify the public app client

Open the `exammaker-dev-spa` app client and confirm that it has no client secret, token revocation is enabled, and the access/ID and refresh-token lifetimes match the documented values. A public browser client must not contain an embedded secret.

![Cognito app client](/fcj-workshop-template/images/5.16_2-cognito-app-client.png)

*Figure 5.16-3. Public Cognito app client configuration.*

## Step 3: Complete the browser verification
- **Verification note:** the checked client configuration still displayed the localhost callback URL. Before claiming production end-to-end login, confirm that the final HTTPS domain callback URL is registered and then repeat the browser login test.

The implementation and verification notes are kept in `docs/runbooks/cognito.md` and the authentication documentation. This page records the observed state without overstating production readiness.

{{% notice info %}}
The AWS resource configuration is present, but the production login claim is conditional until the final HTTPS callback URL is registered and the browser flow is run again. Keep this distinction in the evidence report.
{{% /notice %}}
