---
layout: default
title: Get an access token
nav_order: 3
---

# Obtain an access token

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
