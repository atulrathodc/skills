---
name: stripe-integration
description: Implement idempotent Stripe Checkout, Subscriptions, Billing Portal, and signature-verified webhooks safely.
triggers: [stripe, stripe webhook, checkout session, subscription billing]
aliases: [stripe, billing-webhooks]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# Stripe Integration Best Practices

Build billing flows that are resilient to retries, out-of-order webhooks, and duplicate requests.

## Non-Negotiable Rules

- **Verify webhook signatures against the RAW body**: Call `stripe.webhooks.constructEvent(rawBody, sig, webhookSecret)` before parsing JSON. Never trust unverified webhook payloads or client-side redirect URLs as proof of payment.
- **Idempotency everywhere**:
  - Pass deterministic `idempotencyKey` values on mutating Stripe API calls (Checkout session creation, charges, refunds).
  - Persist processed Stripe `event.id` values in a unique DB column so re-delivered webhooks are safely no-ops.
- **Source of truth**: Treat webhooks (`checkout.session.completed`, `customer.subscription.created/updated/deleted`, `invoice.payment_succeeded/failed`) as the authoritative state sync; fetch current state from Stripe when handling out-of-order events.
- **Fast webhook ACK**: Return `2xx` quickly; offload heavy fulfillment work to a background job if it may exceed Stripe's timeout.
- **Secrets & testing**: Never hardcode live keys (`sk_live_...`); validate flows using Stripe test mode and unit tests mocking signed webhook payloads.
