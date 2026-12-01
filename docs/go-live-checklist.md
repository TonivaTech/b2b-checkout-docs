---
layout: default
title: Integration checklist
nav_order: 7
---

# Integration checklist

Before completing sandbox integration:

- Supply the return-URL base domain, display name, logo, and colors.
- Confirm the account is active, with the intended currencies, providers, and limits.
- Obtain a token from your backend using sandbox credentials.
- Create a checkout with a permitted positive amount and return URL.
- Store the checkout identifier and open the returned checkout URL.
- Retrieve the checkout details by checkout ID from your backend and handle every status.
- Handle the documented errors and unknown failures without treating them as success.
- Confirm credential and checkout-token redaction in logs.

Before going live, confirm with Toniva:

- The **production checkout API base URL** and production credentials.
- Exact return-URL allowlist rules, including scheme, subdomain, port, and path handling.
- Supported amount precision per currency and configured transaction limits.
- External-reference uniqueness rules and idempotency retention/replay behavior.
- Operational retry policy and how to reconcile requests with an unknown outcome.
- How partners authenticate requests to retrieve checkout details.
- Which checkout statuses are final, and any rate limits for retrieving checkout details.

Repeat the agreed end-to-end checks with the production configuration before accepting customer payments.
