---
layout: default
title: Get checkout details
nav_order: 5
---

# Get checkout details

Call `GET /v1/checkouts/{checkout_id}` from your backend with the `checkout_id` returned when you created the checkout. Use this to check the current status, for example when the customer arrives at your `return_url`.

The OpenAPI contract does not specify the authentication requirement for this endpoint. Confirm the required authentication with Toniva before using it. The example below shows the request URL and headers only; it is not a complete authentication example.

```sh
# Add the authentication headers confirmed by Toniva for this endpoint.
# PCP_CHECKOUT_ID is data.checkout_id from the create-checkout response.
curl --fail-with-body --request GET \
  "https://b2b-gateway.toniva.tech/v1/checkouts/${PCP_CHECKOUT_ID}" \
  --header 'Accept: application/json'
```

The `checkout_id` must be a UUID. You can also send the optional `X-Correlation-ID` header described on the [Create a checkout](create-checkout.md) page. Call this endpoint only from your backend; never expose your access token to the browser.

## Successful response

The endpoint returns **HTTP 200 OK**. The following is an illustrative response for a completed checkout; IDs, amounts, provider values, branding and timestamps are examples.

```json
{
  "success": true,
  "status": 200,
  "message": null,
  "data": {
    "checkout_id": "30f8da48-bfca-4141-86ea-2a929ed2176f",
    "external_reference": "order-12345",
    "status": "SUCCEEDED",
    "provider_code": "example-provider",
    "failure_reason": null,
    "providers": [
      {
        "id": "example-provider",
        "title": "Example provider",
        "currency": "USD",
        "payment_currency": "USD",
        "minimum": "1.00",
        "maximum": "1000.00",
        "fee": null
      }
    ],
    "money": {
      "amount": "10.50",
      "currency_code": "USD"
    },
    "paid_money": {
      "amount": "10.50",
      "currency_code": "USD"
    },
    "fee": null,
    "branding": {
      "display_name": "Example Shop",
      "logo_url": "https://shop.example.com/logo.png",
      "colors": ["#F1F5F9", "#FFFFFF", "#0F172A", "#0369A1"]
    },
    "return_url": "https://shop.example.com/checkout/return"
  },
  "meta": {
    "request_id": "req_def456",
    "correlation_id": null,
    "timestamp": "2026-12-01T12:10:00Z",
    "path": "/v1/checkouts/30f8da48-bfca-4141-86ea-2a929ed2176f",
    "pagination": null
  },
  "next_step": null
}
```

As with checkout creation, check the HTTP status, `success`, and response data before using the result.

| Response field | Description |
| --- | --- |
| `data.checkout_id` | The checkout identifier. |
| `data.external_reference` | The `external_id` you supplied when creating the checkout. Check it matches your order. |
| `data.status` | The checkout's current state. See the table below. |
| `data.provider_code` | The payment provider the customer selected, or `null` if none has been selected yet. |
| `data.failure_reason` | A reason for failure, when available; otherwise `null`. |
| `data.providers` | The payment providers offered for this checkout, with their currency, payment currency, optional minimum and maximum amounts, and optional fee. |
| `data.money` | The requested amount and currency. Amounts are decimal strings in major currency units. |
| `data.paid_money` | The amount paid, when available; otherwise `null`. |
| `data.fee` | A fee for the checkout, when available; otherwise `null`. |
| `data.branding` | The display name, optional logo URL and colors shown on the checkout. |
| `data.return_url` | The return URL for this checkout, when available. |
| `meta.request_id` | Retain for troubleshooting. |

## Checkout statuses

| `status` | Meaning |
| --- | --- |
| `CREATED` | The checkout has been created; the customer has not selected a payment provider yet. |
| `PROVIDER_SELECTED` | The customer has selected a payment provider. |
| `PENDING` | Payment is in progress and the result is not yet known. |
| `SUCCEEDED` | The payment succeeded. |
| `FAILED` | The payment failed. Check `failure_reason` when present. |

Base order decisions on this server-side status, never on the customer's arrival at your `return_url` or on query parameters added to it. Treat `CREATED`, `PROVIDER_SELECTED` and `PENDING` as not yet paid. If the status is not final, check again later with a sensible interval and back-off rather than in a tight loop. Before going live, confirm with Toniva which statuses are final and any rate limits for this endpoint.

If the checkout ID is not a valid UUID, the endpoint can return HTTP 422 with a validation error body (see [Other failures](errors.md#other-failures)). Handle any other unsuccessful response as an unknown result, not as a failed or successful payment.
