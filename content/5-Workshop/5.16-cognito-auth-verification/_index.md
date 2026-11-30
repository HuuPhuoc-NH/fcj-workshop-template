---
title: "Cognito Authentication & Verification"
weight: 16
chapter: false
pre: " <b> 5.16. </b> "
---

# Cognito Authentication & Verification

This section documents O8. The deployed authentication foundation uses the `exammaker-dev-users` Cognito User Pool, the `exammaker-dev-spa` public app client, and role groups for `admin`, `head`, and `teacher`.

- **User Pool:** one Singapore-region pool with the project users and Essentials feature plan.
- **App client:** public client with no client secret, token revocation enabled, 60-minute access/ID tokens, and a 7-day refresh token.
- **RBAC groups:** three groups are present and ordered by precedence for application authorization.
- **Verification note:** the checked client configuration still displayed the localhost callback URL. Before claiming production end-to-end login, confirm that the final HTTPS domain callback URL is registered and then repeat the browser login test.

The implementation and verification notes are kept in `docs/runbooks/cognito.md` and the authentication documentation. This page records the observed state without overstating production readiness.
