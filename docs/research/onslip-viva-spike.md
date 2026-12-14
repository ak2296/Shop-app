# Research spike: Onslip + Viva + platform limits

Date: 2026-12-14.
Confidence tags: **verified** means read on an official page. **likely** means inferred from the docs. **unknown** means still to be tested.
Viva's developer pages timed out during the fetch, so the Viva details come from search snippets and must be confirmed in the Viva demo account.

## 1. Onslip authentication (verified)
- The backoffice username and password are **not** the integration credential.
- The API uses Hawk (SHA-256) signing.
- Use an API access token with the identifier `key:{user}+{token}@{realm}`. `{realm}` is the company alias.
- How to get a token: in Backoffice, open the user menu, choose "API Keys & Webhooks", then "Generate Key". You get a key identifier and a Base64 key.
- A token's permissions can only be equal to or less than its user's.
- Libraries: `@onslip/onslip-360-web-api` and `@onslip/hawk` (TypeScript).
- Sources: https://developer.onslip360.com/docs/api-users-guide/general-api-features/authentication-and-authorization and https://github.com/onslip/onslip-360-js-api-demos

## 2. Onslip sandbox (verified)
- A test environment exists at https://test.onslip360.com, with its own Backoffice.
- Access: ask api@onslip.com for a developer account on the test realm.
- Partner programme: https://www.onslip.com/bli-partner/
- Source: https://developer.onslip360.com/docs/integration-guides/integration-checklist

## 3. Onslip read endpoints (verified unless noted)
- `GET ~{realm}/product-groups/` and `GET ~{realm}/products/`. Prices are on the product and include VAT.
- Menus are Button Maps (types `menu` and `menu-section`). The location's `take-out-config.button-map` picks the take-out menu.
- `GET ~{realm}/locations/{id}/take-out-status` returns `configured`, `active`, `enabled` and `open`.
- Stock balances exist per product and location. Path not checked (unknown).
- No opening-hours resource was found. Use `take-out-status.open` (likely).

## 4. Onslip pending-order queue (verified)
Source: https://developer.onslip360.com/docs/integration-guides/order-integration

- Create an order with `POST ~{realm}/orders/` and these fields:
  - `type: "take-out"`
  - `state: "requested"`
  - a unique `order-reference` of at least 24 characters: a 13-digit millisecond timestamp plus a UUID
  - `location`, `items`, an optional `end-date` (the pickup time) and `auth-code`
- Staff see the order in the POS with a chime, then accept or reject it:
  - Accept sets `active`. The order can then move to `shipped` and then `fulfilled`.
  - Reject sets `cancelled`.
- `items` is read only when staff accept the order. Later edits to it are ignored.
- Requires the `take-out-orders` feature and the `show-orders` and `edit-orders` permissions.
- Outcome signal: create an `orders` webhook trigger with the query `type=take-out`.
  - The webhook request carries a Hawk `authorization` header. Verify it with `@onslip/hawk`.
  - Polling is strongly discouraged.
  - Retry behaviour is not documented.
  - Source: https://developer.onslip360.com/docs/api-users-guide/general-api-features/triggers-and-web-hooks

## 5. Recording the sale as already paid (likely)
- An order's `payments` array holds prepayments. They are applied when the order completes.
- You can define a custom payment method with `hidden: true`. Cashiers cannot select a hidden method; it is meant for prepaid orders added by code.
- `payment-reference` prints on the receipt. The `pre-authorized` flag finalises an external payment without user interaction.
- Plan: create a hidden custom method called "Twins app (Viva online)" and use the Viva transaction id as `payment-reference`.
- **Not yet tested:**
  - whether this avoids opening the card terminal
  - whether an order in the `requested` state may carry `payments`
- Source: https://developer.onslip360.com/docs/api-users-guide/resources-and-endpoints/payment-methods

## 6. Viva (partly verified)
- Demo environment:
  - token: `https://demo-accounts.vivapayments.com/connect/token`
  - API: `https://demo-api.vivapayments.com`
  - checkout: `https://demo.vivapayments.com/web/checkout?ref={OrderCode}`
- Production environment: `accounts.vivapayments.com` and `api.vivapayments.com`.
- Authentication: OAuth2 client credentials, using the Smart Checkout credentials from Settings > API Access.
- Pre-authorization:
  - Works with Smart Checkout only.
  - The merchant must enable "pre-auth captures via API".
  - Create the order with `POST /checkout/v2/orders` with the pre-auth flag set. The exact field name is not confirmed; it is probably `preAuth`.
- Capture uses the Create Transaction call.
- Void uses `DELETE /api/transactions/{transactionId}?amount=`.
- A hold expires after a period Viva does not state. Treat 31 days as the upper bound. This app only needs minutes.
- Webhooks:
  - 1796 Transaction Payment Created
  - 1797 Reversal Created
  - 1798 Transaction Failed
  - Viva retries until it receives HTTP 200.
  - It is unknown whether 1796 fires for a pre-auth.
- Android: Smart Checkout is a hosted page. Open it in a Chrome Custom Tab or WebView. No native e-commerce SDK was found.
- Sources: https://developer.viva.com/tutorials/payments/handle-pre-authorizations/ and https://developer.viva.com/webhooks-for-payments/

## 7. Who captures the payment (likely)
Onslip's documentation does not describe Onslip capturing a Viva e-commerce pre-authorization. The card-present flow you saw on the POS is a different transaction. **Our backend must capture the payment when staff accept the order.** See the architecture decision record (ADR).

## 8. Platform limits (verified)
- Firebase Spark (free):
  - Cloud Functions are **not available**.
  - Firestore allows 1 GiB of storage, 50K reads, 20K writes and 20K deletes per day.
  - Auth allows 50K monthly active users.
  - **Phone (SMS) authentication is not available.**
  - FCM is free.
  - Going over a quota switches that product off until the next day.
  - Adding a billing account upgrades the project to Blaze automatically.
- Cloudflare Workers (free):
  - 100K requests per day
  - 10 ms CPU per invocation
  - 50 subrequests per invocation
  - 5 Cron Triggers per account
  - KV and D1 are available
- Sources: https://firebase.google.com/pricing and https://developers.cloudflare.com/workers/platform/limits/

## 9. Verdict: GO, with gates
Each of these would change the design if it fails:
1. Viva demo cannot do Smart Checkout pre-authorization.
2. A hidden Onslip payment method still triggers the terminal.
3. The Onslip webhook does not report `active` or `cancelled`.
4. The live Onslip realm cannot enable `take-out-orders` or issue an API key.

### Questions for Onslip (api@onslip.com)
- Access to the test realm.
- The intended way to record an online Viva payment.
- Whether an order in the `requested` state may carry `payments`.
- Webhook retry and signature behaviour.
- The stock and opening-hours endpoints.

### Questions for Viva
- The exact pre-auth flag name.
- How long a hold lasts.
- Whether the 1796 webhook fires for a pre-auth.
- Whether partial capture is allowed.
- How the checkout page returns to the app.
- Whether the shop's existing Onslip-linked merchant account can also use Smart Checkout.
