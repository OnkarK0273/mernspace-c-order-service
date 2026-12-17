---
name: payment-api
description: Work on this service's payment API, payment-provider integrations, checkout clients, and payment webhooks.
---

# Payment API

Use this skill only for the payment API and its direct integrations. Keep changes scoped to payment behavior; do not modify unrelated order, customer, or infrastructure functionality.

## Service structure

- `src/payment/paymentTypes.ts` defines the provider-neutral `PaymentGW` contract and payment session types.
- `src/payment/stripe.ts` implements that contract with Stripe Checkout.
- `src/order/orderController.ts` creates orders and calls `PaymentGW.createSession` for card payments. It currently returns `{ paymentUrl }` to the client.
- `src/payment/paymentController.ts` processes payment webhooks and updates order payment status.
- `src/payment/paymentRouter.ts` mounts the provider webhook at `POST /payments/webhook`; `src/app.ts` mounts that router.
- `src/order/orderRouter.ts` and `src/payment/paymentRouter.ts` currently instantiate `StripeGW`.

## Implementation guidance

- Keep provider-specific SDK calls and data formats inside a provider adapter. Reuse or extend `PaymentGW` where its contract fits; change the contract and every call site deliberately when another provider needs different checkout data.
- Never trust a client-reported payment result. Update an order to paid only after verifying the provider's signature or retrieving the payment from the provider, and confirm the provider's order/session maps to the expected internal order and amount.
- Verify webhook signatures against the exact raw request body using the provider's webhook secret. The app currently installs `express.json()` before its routers; account for this when implementing raw-body verification. A webhook response must not indicate success if verification or required processing failed.
- Make webhook processing safe for retries and duplicate events. Avoid duplicate order status changes or duplicate downstream payment-status events.
- Keep secrets on the server in configuration/environment; never return secret keys or expose them to the client. Return only the provider's publishable/public key and the checkout data required by that provider.
- Preserve idempotency when creating provider payment sessions/orders, and use integer minor currency units as required by the provider. Validate currency and amount conversions rather than relying on client-supplied totals.
- For React or Expo clients, document the response shape and the relevant browser/app return flow. Do not treat redirect/deep-link success as proof of payment; wait for verified server-side confirmation.

## Replacing or adding a provider

Razorpay is a separate payment provider, not a feature routed through Stripe. An integration should add a Razorpay adapter and configure the order/payment routes to use it instead of—or explicitly alongside—`StripeGW`. Follow Razorpay's own checkout, signature-verification, and webhook requirements. Update the client contract as needed: Razorpay Checkout generally needs the server-created Razorpay order details and public key, rather than only Stripe's `paymentUrl`.

When changing providers, keep internal order identifiers and payment states consistent, verify the provider's payment belongs to the order before publishing a paid event, and remove Stripe-specific assumptions only where required by the change.
