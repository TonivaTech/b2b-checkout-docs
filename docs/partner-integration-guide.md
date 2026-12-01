---
layout: default
title: PCP partner integration guide
---

# PCP partner integration guide

PCP (Partner Checkout Provider) lets you create a hosted checkout and send your customer to it.

The integration has two phases:

1. **Onboarding:** agree your account configuration and receive API credentials.
2. **Integration:** your backend obtains an access token, creates a checkout, and returns the checkout URL to your frontend so the customer can open it.

This guide covers the flow through opening checkout. Payment-status APIs and webhooks are not covered.

## 1. Complete onboarding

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

## 2. Choose the environment

| Environment | Token endpoint | Checkout API base URL |
| --- | --- | --- |
| Sandbox | `https://auth.toniva.io/realms/sandbox/protocol/openid-connect/token` | `https://b2b-gateway.toniva.tech` |
| Production | `https://auth.toniva.io/realms/production/protocol/openid-connect/token` | **Pending confirmation from Toniva** |

Use the credentials and token endpoint for the environment you are integrating with. Obtain the production gateway URL before going live; do not assume the sandbox gateway is also the production gateway.

The examples below use sandbox. Replace example values with your onboarding configuration. Never use real credentials in shared examples.

## 3. Obtain an access token

From your backend, send a form-encoded OAuth 2.0 client-credentials request:

```sh
# Supply these variables securely in your backend environment:
# PCP_CLIENT_ID and PCP_CLIENT_SECRET.
curl --fail-with-body --request POST \
  'https://auth.toniva.io/realms/sandbox/protocol/openid-connect/token' \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode "client_id=${PCP_CLIENT_ID}" \
  --data-urlencode "client_secret=${PCP_CLIENT_SECRET}"
```

An illustrative token response is shown below. The token is a placeholder and the lifetime is an example, not a guaranteed value; additional fields may be present.

```json
{
  "access_token": "<access-token>",
  "token_type": "Bearer",
  "expires_in": 300
}
```

`expires_in` is the token lifetime in seconds. Use the returned `access_token` in the checkout request's `Authorization: Bearer ...` header.

Reuse a token only while it is valid, using its returned expiry rather than a hard-coded lifetime. Obtain another token with the same client-credentials flow when needed. If authentication fails, check the HTTP response, credentials, and selected environment before proceeding. Never attempt checkout creation with an absent or invalid token.

## 4. Create a checkout

Call `POST /v1/checkouts` from your backend with the access token.

```sh
# PCP_ACCESS_TOKEN is the access_token returned in step 3.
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

### Request fields

All four fields are required. Do not send additional fields.

| Field | Format | Description |
| --- | --- | --- |
| `amount` | Positive decimal string or JSON number | Amount in **major currency units**: `"10.50"` with `"USD"` means USD 10.50, not 10.50 cents. Decimal strings avoid floating-point rounding in your application. Zero is not a valid checkout amount. Use your configured limits and confirm supported decimal precision during onboarding. |
| `currency` | String | Currency enabled during onboarding, for example `"USD"`. |
| `return_url` | Absolute URI, up to 2,083 characters | The partner URL the customer can return to. Use a URL approved for your configured return-URL base domain. Confirm exact matching rules with Toniva; do not assume subdomains or arbitrary paths are allowed. |
| `external_id` | Non-empty string | Your reference for this checkout, for example an order reference. Avoid conflicting references; confirm uniqueness rules during onboarding. |

### Optional request headers

| Header | Description |
| --- | --- |
| `Idempotency-Key` | A stable key for one state-changing operation, up to 255 characters. Reuse it for retries of that same operation and keep the payload unchanged. Use a new key for a new operation. The gateway generates a key if omitted; supplying your own lets you retain it across retries. |
| `X-Correlation-ID` | A UUID for request correlation. The gateway generates a UUID if this header is missing or invalid. |

Confirm idempotency retention, replay behavior, and retry policy with Toniva before implementing automated retries. If a timeout leaves the outcome unknown, do not blindly create another checkout using a different key or order reference.

### Successful response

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

## 5. Open the hosted checkout

Return `data.checkout_url` from your backend to your frontend and navigate the customer's browser to that URL. Use the returned URL as-is; do not construct a URL from `checkout_id` or modify its token.

Treat checkout URLs as sensitive. Do not expose them in analytics or logs. The hosted checkout handles provider selection and the payment handoff; your integration does not need to call the checkout UI's internal endpoints.

The `return_url` is a navigation destination, **not proof of payment**. Neither successful checkout creation nor the customer's arrival at that URL confirms payment. Agree the payment-result verification flow with Toniva before fulfilling orders; status APIs and webhooks are outside this guide.

## 6. Handle checkout errors

Business errors use the problem-response shape shown below. Check the HTTP status and `type` or `title`, rather than parsing the human-readable `detail`. Show an appropriate customer-facing message while retaining the `traceId` for support. Do not expose credentials or tokens in support logs.

| HTTP status | `title` | Recommended action |
| --- | --- | --- |
| 403 | `partner_inactive` | Contact Toniva to activate the partner account. Retrying unchanged will not resolve account inactivity. |
| 404 | `partner_not_found` | Check the environment and credentials with Toniva and confirm onboarding is complete. |
| 409 | `external_reference_conflict` | Reconcile the order reference with the existing checkout before creating another. Do not change the reference blindly to bypass the conflict. |
| 422 | `return_url_not_allowed` | Use an approved return URL or arrange an onboarding configuration update. |
| 422 | `currency_not_allowed` | Use a currency enabled for your account or contact Toniva to update the configuration. |
| 422 | `amount_out_of_range` | Check the requested amount against the limits agreed during onboarding. |
| 422 | `no_provider_available` | Confirm a provider is configured and available for this request with Toniva. Do not repeatedly submit the same request without resolving availability. |

The supplied error examples use `/api/v1/checkouts` in `instance`. This identifies the problem occurrence; it does not change the public request route, which is **`/v1/checkouts`**.

### Partner inactive

```json
{
  "type": "urn:problem:partner-inactive",
  "title": "partner_inactive",
  "status": 403,
  "detail": "The partner account is inactive",
  "instance": "/api/v1/checkouts",
  "traceId": "req_abc123",
  "timestamp": "2026-12-01T12:00:00Z"
}
```

### Partner not found

```json
{
  "type": "urn:problem:partner-not-found",
  "title": "partner_not_found",
  "status": 404,
  "detail": "Partner not found",
  "instance": "/api/v1/checkouts",
  "traceId": "req_abc123",
  "timestamp": "2026-12-01T12:00:00Z"
}
```

### External reference conflict

```json
{
  "type": "urn:problem:external-reference-conflict",
  "title": "external_reference_conflict",
  "status": 409,
  "detail": "The external reference conflicts with an existing checkout",
  "instance": "/api/v1/checkouts",
  "traceId": "req_abc123",
  "timestamp": "2026-12-01T12:00:00Z"
}
```

### Return URL not allowed

```json
{
  "type": "urn:problem:return-url-not-allowed",
  "title": "return_url_not_allowed",
  "status": 422,
  "detail": "The supplied return URL is not allowed",
  "instance": "/api/v1/checkouts",
  "traceId": "req_abc123",
  "timestamp": "2026-12-01T12:00:00Z"
}
```

### Currency not allowed

```json
{
  "type": "urn:problem:currency-not-allowed",
  "title": "currency_not_allowed",
  "status": 422,
  "detail": "The requested currency is not allowed",
  "instance": "/api/v1/checkouts",
  "traceId": "req_abc123",
  "timestamp": "2026-12-01T12:00:00Z"
}
```

### Amount out of range

```json
{
  "type": "urn:problem:amount-out-of-range",
  "title": "amount_out_of_range",
  "status": 422,
  "detail": "The requested amount is outside the partner limits",
  "instance": "/api/v1/checkouts",
  "traceId": "req_abc123",
  "timestamp": "2026-12-01T12:00:00Z"
}
```

### No provider available

```json
{
  "type": "urn:problem:no-provider-available",
  "title": "no_provider_available",
  "status": 422,
  "detail": "No payment provider is available",
  "instance": "/api/v1/checkouts",
  "traceId": "req_abc123",
  "timestamp": "2026-12-01T12:00:00Z"
}
```

### Other failures

These seven business errors are not an exhaustive list of HTTP failures. In particular, request-schema validation can also return HTTP 422 with a different body: a `detail` array containing validation issues with `loc`, `msg`, and `type`. Validate required fields and their formats, and do not assume every 422 is one of the business errors above.

Handle authentication failures, unexpected responses, and network failures explicitly. Do not redirect customers unless checkout creation has succeeded and a valid checkout URL is present. For unresolved failures, share the environment, HTTP status, timestamp, and available request/trace identifier with Toniva, without secrets or tokens.

## 7. Integration checklist

Before completing sandbox integration:

- Supply the return-URL base domain, display name, logo, and colors.
- Confirm the account is active, with the intended currencies, providers, and limits.
- Obtain a token from your backend using sandbox credentials.
- Create a checkout with a permitted positive amount and return URL.
- Store the checkout identifier and open the returned checkout URL.
- Handle the documented errors and unknown failures without treating them as success.
- Confirm credential and checkout-token redaction in logs.

Before going live, confirm with Toniva:

- The **production checkout API base URL** and production credentials.
- Exact return-URL allowlist rules, including scheme, subdomain, port, and path handling.
- Supported amount precision per currency and configured transaction limits.
- External-reference uniqueness rules and idempotency retention/replay behavior.
- Operational retry policy and how to reconcile requests with an unknown outcome.
- The payment-result verification process required before fulfilling an order.

Repeat the agreed end-to-end checks with the production configuration before accepting customer payments.
