---
layout: default
title: Handle errors
nav_order: 6
---

# Handle checkout errors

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

## Partner inactive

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

## Partner not found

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

## External reference conflict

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

## Return URL not allowed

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

## Currency not allowed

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

## Amount out of range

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

## No provider available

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

## Other failures

These seven business errors are not an exhaustive list of HTTP failures. In particular, request-schema validation can also return HTTP 422 with a different body: a `detail` array containing validation issues with `loc`, `msg`, and `type`. Validate required fields and their formats, and do not assume every 422 is one of the business errors above.

Handle authentication failures, unexpected responses, and network failures explicitly. Do not redirect customers unless checkout creation has succeeded and a valid checkout URL is present. For unresolved failures, share the environment, HTTP status, timestamp, and available request/trace identifier with Toniva, without secrets or tokens.
