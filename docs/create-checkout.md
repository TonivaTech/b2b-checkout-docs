---
layout: default
title: Create a checkout
nav_order: 4
---

# Create a checkout

Call `POST /v1/checkouts` from your backend with the access token.

```sh
# PCP_ACCESS_TOKEN is the access_token returned by the authentication flow.
# PCP_IDEMPOTENCY_KEY identifies this creation operation.
# Keep the same key and payload when retrying that operation.
curl --fail-with-body --request POST \
  'https://b2b-gateway.toniva.tech/v1/checkouts' \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/json' \
  --header "Authorization: Bearer ${PCP_ACCESS_TOKEN}" \
  --header "Idempotency-Key: ${PCP_IDEMPOTENCY_KEY}" \
  --data '{
    "amount": "10.50",
    "currency": "USD",
    "return_url": "https://shop.example.com/checkout/return",
    "external_id": "order-12345"
  }'
```

This example assumes USD and the return URL are enabled for your account and the amount is within your limits.

## Request fields

All four fields are required. Do not send additional fields.

| Field | Format | Description |
| --- | --- | --- |
| `amount` | Positive decimal string or JSON number | Amount in **major currency units**: `"10.50"` with `"USD"` means USD 10.50, not 10.50 cents. Decimal strings avoid floating-point rounding in your application. Zero is not a valid checkout amount. Use your configured limits and confirm supported decimal precision during onboarding. |
| `currency` | String | Currency enabled during onboarding, for example `"USD"`. |
| `return_url` | Absolute URI, up to 2,083 characters | The partner URL the customer can return to. Use a URL approved for your configured return-URL base domain. Confirm exact matching rules with Toniva; do not assume subdomains or arbitrary paths are allowed. |
| `external_id` | Non-empty string | Your reference for this checkout, for example an order reference. Avoid conflicting references; confirm uniqueness rules during onboarding. |

## Optional request headers

| Header | Description |
| --- | --- |
| `Idempotency-Key` | A stable key for one state-changing operation, up to 255 characters. Reuse it for retries of that same operation and keep the payload unchanged. Use a new key for a new operation. The gateway generates a key if omitted; supplying your own lets you retain it across retries. |
| `X-Correlation-ID` | A UUID for request correlation. The gateway generates a UUID if this header is missing or invalid. |

Confirm idempotency retention, replay behavior, and retry policy with Toniva before implementing automated retries. If a timeout leaves the outcome unknown, do not blindly create another checkout using a different key or order reference.

## Successful response

The endpoint returns **HTTP 201 Created**. The following is an illustrative response; IDs, URLs, timestamps, and expiry are examples, not fixed values or a promised checkout lifetime.

```json
{
  "success": true,
  "status": 201,
  "message": null,
  "data": {
    "checkout_id": "30f8da48-bfca-4141-86ea-2a929ed2176f",
    "checkout_url": "https://checkout.example.com/c/example-token",
    "expires_at": "2026-12-01T12:30:00Z",
    "status": "CREATED"
  },
  "meta": {
    "request_id": "req_abc123",
    "correlation_id": null,
    "timestamp": "2026-12-01T12:00:00Z",
    "path": "/v1/checkouts",
    "pagination": null
  },
  "next_step": null
}
```

Check the HTTP status, `success`, and response data before continuing. A failed response or missing checkout URL must be handled as an error, not as a successful checkout.

| Response field | Use |
| --- | --- |
| `data.checkout_id` | Store the checkout identifier alongside your order reference. |
| `data.checkout_url` | Open this hosted checkout URL for the customer. |
| `data.expires_at` | The checkout expiry timestamp. Do not hard-code a lifetime. |
| `data.status` | The checkout's current state; the example is `CREATED`. Creation does not mean payment has succeeded. |
| `meta.request_id` | Retain for troubleshooting, without logging credentials or checkout URL tokens. |

## Open the hosted checkout

Return `data.checkout_url` from your backend to your frontend and navigate the customer's browser to that URL. Use the returned URL as-is; do not construct a URL from `checkout_id` or modify its token.

Treat checkout URLs as sensitive. Do not expose them in analytics or logs. The hosted checkout handles provider selection and the payment handoff; your integration does not need to call the hosted checkout page's own endpoints.

The `return_url` is a navigation destination, **not proof of payment**. Neither successful checkout creation nor the customer's arrival at that URL confirms payment. Check the checkout status from your backend, as described on the [Get checkout details](checkout-details.md) page.
