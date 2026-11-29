---
draft: true
title: "Cognito and user management"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

# Amazon Cognito and user management

## Authentication flow

The frontend redirects a user to the Cognito managed login page. After sign-in, Cognito returns tokens to the configured callback URL. The frontend stores the session according to the application implementation and sends an access token when calling the API.

> **Image placeholder — `5.5-01-user-pool-overview.png`**  
> Capture the User Pool overview showing the pool name and Region. Do not show user passwords or unnecessary user attributes.

## App Client configuration

The App Client defines the OAuth settings used by the frontend: callback URLs, sign-out URLs, allowed identity provider, authorization code grant, and OpenID scopes. The callback URL must match the deployed frontend route exactly.

> **Image placeholder — `5.5-02-app-client-login-pages.png`**  
> Capture the App Client login-page configuration. Hide the client secret if a secret exists; a public browser client should not expose one.

## Authorization after authentication

Authentication proves who the user is. Authorization determines what the user may do. The API validates token issuer, client, expiration, and token use, then reads the effective application permissions and account status from RDS. This allows administrators to change access without relying only on an old token.

## Safe user-management evidence

Use a test account or a cropped user list. Do not capture passwords, temporary passwords, recovery codes, or personal data that is not needed to prove the step.

## Evidence checklist

- [ ] User Pool overview.
- [ ] App Client callback and sign-out URLs.
- [ ] Successful sign-in followed by an authenticated application page.
- [ ] Backend authorization is explained separately from authentication.
- [ ] No password, client secret, token, or recovery code visible.
