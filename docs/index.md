---
layout: default
title: Overview
nav_order: 1
---

# PCP Partner Documentation

PCP (Partner Checkout Provider) lets you create a hosted checkout for your customers. Use this guide to onboard, authenticate from your backend, create a checkout, direct your customer to the hosted page, and retrieve the checkout's status and details.

## Integration steps

1. [Complete onboarding](onboarding.md): share your return-URL base domain and branding details; confirm your configured currencies, providers, and limits.
2. [Get an access token](authentication.md) using your client credentials.
3. [Create a checkout](create-checkout.md) and open the returned checkout URL.
4. [Get checkout details](checkout-details.md) by checkout ID and handle the returned status.
5. [Handle errors](errors.md) and unknown responses.
6. Use the [integration checklist](go-live-checklist.md) before sandbox completion and production launch.

Keep client credentials and access tokens on your backend. A customer's return to your site does not by itself prove payment; check the checkout details from your backend. Webhooks are not covered in this guide.
