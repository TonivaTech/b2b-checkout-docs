---
layout: default
title: Onboarding
nav_order: 2
---

# Complete onboarding

Provide Toniva with:

| Item | Purpose |
| --- | --- |
| Return-URL base domain | The partner domain customers can return to, for example `https://shop.example.com`. Confirm permitted return URLs during onboarding. |
| Display name | The partner name to show at checkout. |
| Logo | The partner logo to show at checkout. |
| Brand colors | The colors to use for the checkout appearance. |

During onboarding, Toniva configures your available currencies, payment providers, and applicable limits, including permitted transaction amounts. Availability is specific to your partner account; do not assume every currency or provider is enabled.

Toniva supplies your **client ID** and **client secret**. Complete onboarding and confirm your account is active before sending checkout requests.

Keep the client secret and access tokens on your backend. Do not embed them in frontend code, mobile applications, URLs, source control, or logs. Transfer and store credentials securely.

## Choose the environment

| Environment | Token endpoint | Checkout API base URL |
| --- | --- | --- |
| Sandbox | `https://auth.toniva.io/realms/sandbox/protocol/openid-connect/token` | `https://b2b-gateway.toniva.tech` |
| Production | `https://auth.toniva.io/realms/production/protocol/openid-connect/token` | **Pending confirmation from Toniva** |

Use the credentials and token endpoint for the environment you are integrating with. Obtain the production gateway URL before going live; do not assume the sandbox gateway is also the production gateway.

The examples below use sandbox. Replace example values with your onboarding configuration. Never use real credentials in shared examples.
