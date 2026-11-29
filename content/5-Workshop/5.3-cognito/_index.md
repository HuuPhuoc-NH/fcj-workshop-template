---
title: "Amazon Cognito Setup"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

# Amazon Cognito Setup

The Cognito User Pool provides sign-in and token issuance. The App Client defines the callback URL, sign-out URL, authorization-code flow, and OpenID scopes used by the frontend.

The backend validates issuer, client, expiration, and token use, then checks application permissions and account status in RDS. Authentication identifies the user; authorization decides what that user may do.

> **Image placeholder — `5.3-01-user-pool.png`**  
> Capture the User Pool overview and Region. Do not show passwords.

> **Image placeholder — `5.3-02-app-client.png`**  
> Capture callback/sign-out URLs and scopes. Hide any client secret.

## Validation

Sign in with a test account, open an authenticated page, and perform one safe API request. Never capture the access token.
