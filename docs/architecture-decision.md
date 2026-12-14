# Twins App: Architecture Decision Record

Status: **Accepted for Phase 1** (planning). Date: 2026-12-14. Based on the owner's answers and the research spike.
Related documents:
- `research/onslip-viva-spike.md`: the API facts and their sources
- `ux-spec.md`
- `folder-structure.md`
- `database-schema.md`
- `test-strategy.md`
- `roadmap.md`

## 1. Context

Twins App is a customer ordering app for a shop that already uses the **Onslip POS** (on an iPad) and **Viva** for card payments. Customers log in, order from the shop's menu, and pay in the app.

The order goes into the shop's POS as a **waiting order**, so staff who are busy with customers in the shop are not interrupted. Payment is only **held** (a pre-authorization). When staff accept the order at the POS, the payment is captured and the sale is recorded like any purchase made in the shop. If staff reject the order, or do not answer in time, the hold is released and the customer pays nothing.

Owner constraints:

1. **Rule 1 (most important):** the shop is live. Development must never write to the live POS and never create real payments, because that would create extra sale records and confuse staff. Reading from the live POS is allowed.
2. Use only what the shop already has (Onslip and Viva), plus Firebase on the free plan and one small free server function.
3. Android first, built with Flutter.
4. One shop now. Later, possibly every shop that uses Onslip, if Onslip becomes a partner.
5. Login is required, so the shop can trace fake orders. Table booking, possibly with a charge, is wanted later.
6. Swedish and English, with a language selector in Settings.

## 2. Decisions

### D1. Mobile app: Flutter, Android first
- Dart and Flutter with Material 3. iOS can be added later from the same code.
- Libraries:
  - Riverpod for state
  - go_router for navigation
  - Flutter gen-l10n with ARB files for Swedish (`sv`) and English (`en`). The app always starts in Swedish, whatever the device language. The user can switch to English in Settings.
  - `firebase_auth`, `cloud_firestore` and `firebase_messaging`
- Payment uses Viva **Smart Checkout**, a page hosted by Viva. The app opens it in a Chrome Custom Tab, and the customer returns to the app through an Android App Link.
- *Why:* the owner suggested Flutter. Card data then never touches our code, which keeps PCI scope minimal.

### D2. Backend: one Cloudflare Worker
- One Worker written in TypeScript, on the free plan.
- **It is the only place that holds secrets:**
  - the Onslip Hawk API key
  - the Viva OAuth client
  - the Firebase service account
- It does these jobs:
  - It creates Viva payment orders.
  - It receives the Viva and Onslip webhooks.
  - It creates the Onslip take-out order.
  - It captures or voids the payment.
  - It writes the order state to Firestore and sends push notifications.
- One Cron Trigger runs every minute. It reconciles orders and expires stale holds. Every 15 minutes it also syncs the menu.
- *Why:*
  - Secrets must not live in the app, because anyone can extract them from an APK.
  - Firebase Cloud Functions need the paid Blaze plan.
  - The shop's iPad cannot act as a server.
  - Workers' free tier is 100K requests per day, far above what this app needs.
- *Rejected:*
  - Running the backend on the shop's iPad.
  - Firebase Functions: needs the Blaze plan.
  - Calling the APIs directly from the app: the secrets would leak.

### D3. Database: Firestore is the single source of truth
- Firestore on the Spark (free) plan stores users, the cached menu, orders, payments, webhook records and push tokens.
- **Only the Worker writes** orders and payments. It uses the Firestore REST API with the service account.
- Clients can read only the public menu and their own orders. This gives the app live order status for free.
- *Why:* one database instead of two, with realtime status built in. The writes on a busy day are well under 20K (checked in `database-schema.md`).
- *Rejected:* Cloudflare D1 plus Firestore. That would mean two sources of truth, and the app would have to poll for status.

### D4. The order state machine lives on the server
Main path:

`draft` → `payment_pending` → `authorized` (Viva hold placed) → `queued` (Onslip order created, state `requested`) → `accepted` (Onslip `active`) → `captured` → `ready` (Onslip `shipped`, if signalled) → `completed` (`fulfilled`)

Failure branches:
- `payment_failed`
- `rejected` → `voided`
- `expired` → `voided`. This happens when staff do not answer within the shop's window, 10 minutes by default. The Worker then cancels the Onslip order and voids the hold.
- `capture_failed`. This alerts the shop.

Rules:
- Every transition is idempotent. The keys are the Onslip `order-reference` (a 13-digit millisecond timestamp plus a UUID) and the Viva transaction id.
- Every order has an append-only event log.
- The every-minute cron fixes any missed webhooks.

### D5. Rule 1 is enforced in code, not just as policy
There are three independent layers:
1. **Separate environments.** The `dev` environment only knows `test.onslip360.com` and the Viva demo hosts (`demo-api.vivapayments.com` and `demo-accounts.vivapayments.com`). The live realm key is never placed in dev configuration.
2. **An outbound guard.** Every outbound call goes through one fetch wrapper. It refuses any request other than GET to a production Onslip or Viva host unless `LIVE_WRITES_ENABLED` is exactly `"true"`. That variable is unset by default and is set only at go-live, by the owner.
3. **Credential scope.**
   - The live Onslip API key is generated **read-only** (no `edit-orders`) until go-live. Onslip tokens can only narrow a user's permissions, so this is a real limit.
   - No Viva production credentials are created or stored until go-live.

QA proves all three layers with tests and a CI check (see `test-strategy.md`).

### D6. Authentication
- Firebase Auth with **Google sign-in** and **email and password**. The email must be verified before the customer can pay.
- **Phone or SMS login is not used.** It is not available on Spark.
- The Worker verifies the Firebase ID token on every call from the app.
- The app has an account deletion screen, which Google Play requires.

### D7. Payments: the Worker captures when staff accept
Research found no way for Onslip to capture an online Viva pre-authorization. The card-present flow the owner saw at the POS is a different transaction. The working design is:

1. The app asks the Worker for a payment. The Worker creates a Viva Smart Checkout order with pre-authorization, and the app opens the checkout page.
2. The Viva webhook, or a status check, confirms the hold. The Worker then creates the Onslip take-out order with state `requested`.
3. The prepayment is recorded on the Onslip order with a **hidden custom payment method** called "Twins app (Viva online)". Its `payment-reference` is the Viva transaction id, so the sale is recorded like an in-shop purchase and is clearly marked as an app payment.
4. When staff accept, Onslip sends the Worker a webhook with state `active`, and the Worker captures the Viva payment.
5. When staff reject (`cancelled`), or the order expires, the Worker voids the hold.

### D8. Multiple shops from day one
- Every document belongs to a `shopId` (Firestore path `shops/{shopId}/...`).
- Each shop has its own settings: Onslip realm, location id, answer window, open or paused flag, and the hidden payment method id.
- Phase 1 has one shop and no shop picker. The picker can be added later without restructuring.

### D9. Table booking is Phase 2
- The schema is reserved now.
- A deposit or no-show fee would use the same Viva pre-authorization, capture and void mechanism.
- Whether a booking needs a charge, and how much, is still open.

### D10. One repository
The repository root holds `app/` (Flutter), `worker/` (Cloudflare), `firebase/` (rules and indexes) and `docs/`. `.gitignore` excludes all secrets and keystores.

### D11. Notifications
- Firebase Cloud Messaging (free) for push notifications when the order changes state. The Worker sends them through the FCM HTTP v1 API.
- The app also shows live status from Firestore, so a missed push loses nothing.

## 2b. Amendments after team review (accepted)

These come from the engineering review recorded in `database-schema.md`. Where they conflict with section 2, these amendments win.

- **A1. Two Firebase projects: `twins-dev` and `twins-prod`.** The dev Worker and the dev app flavour use only `twins-dev`, so a dev bug cannot touch production data. (This extends D3 and D5.)
- **A2. The outbound guard uses an allowlist of hosts per environment**, not only a deny list. Any host that is not on the allowlist is refused. Redirects to a host outside the allowlist are refused. Production hosts allow GET only, unless `LIVE_WRITES_ENABLED="true"`. (This replaces D5 layer 2.)
- **A3. Before go-live, the production Worker cannot register the Onslip webhook or fetch a Viva token.** Both are non-GET calls to live hosts. They happen only in Phase 7, step by step, using the go-live checklist in `roadmap.md`.
- **A4. Each cron tick processes at most 8 orders**, to stay under 50 subrequests per invocation. Any remaining orders are picked up by the next tick.
- **A5. The state machine has these additions** (the transition table in `database-schema.md` is authoritative):
  - `authorized` → `voided` when creating the Onslip order fails.
  - `accepted`/`captured` → `refunded` when staff cancel after accepting. The Worker voids the payment the same day; otherwise it refunds.
  - `draft` is never stored. It exists only as the cart on the device. An order document is first created in the `payment_pending` state.
  - Each closed order has a `closedReason` field (`rejected`, `expired`, `queue_failed`, `cancelled_by_shop`). The app uses it to choose the customer wording, so `voided` remains a payment fact rather than a message to the customer.
- **A6. Capture runs as soon as the accept webhook arrives**, while the order is still being prepared. If capture fails after 3 retries, the order moves to `capture_failed`. An alert asks staff to hold the order until it is handled.
- **A7. The Firestore order document id is the Onslip `order-reference`.** The client generates it, and the Worker validates its format. Each state transition is one Firestore commit, which creates the event `t_<toStatus>` on the condition that it does not already exist. That condition is the idempotency check.
- **A8. The cart is client-side only.** The Worker reprices every order from its own copy of the menu and never trusts prices sent by the app.
- **A9. After the customer verifies their email, the app refreshes the Firebase ID token.** Without that, the Worker would still block the now-verified user at payment.
- **A10. Data retention:** orders stay in Firestore for 13 months. After that they are exported in anonymised form and deleted. Onslip and Viva remain the legal accounting record. **The owner's accountant must confirm this** against Bokföringslagen (the Swedish bookkeeping act).
- **A11. Firebase has no hard cap on the free plan.** Set a usage alert at 70% of the daily Firestore quota.

## 3. Go/no-go gates (must pass in the sandbox before building the full flow)

| Gate | Test | If it fails |
|---|---|---|
| G1 | Viva demo: Smart Checkout pre-authorization, then capture, then void | Ask Viva to enable "pre-auth captures via API". If that is impossible, capture at payment time and refund on reject. Customers would then see a charge followed by a refund. |
| G2 | On test.onslip360.com: a `requested` order that carries a prepayment with a hidden custom method does **not** open the card terminal, and the sale records correctly | Try an `external-payment-voucher` method, or attach the payment only after capture. Ask Onslip for the intended pattern. |
| G3 | The Onslip `orders` webhook reports `active` and `cancelled` | Fall back to Event Streams, or polling at a low rate as a last resort. |
| G4 | The owner checks that the live realm can enable `take-out-orders` and issue an API key (read-only for now) | The concept is blocked until Onslip enables it. |

## 4. Known risks

- **Capture fails after staff accept.** This is rare, but the sale is already in the POS. Mitigation: retry capture, then mark the order `capture_failed` and alert the shop by push or email for manual handling.
- **Prepayment shown as paid before capture.** This is tied to G2. Pick the safest pattern during the sandbox tests.
- **The Viva hold expiry is undocumented.** It is irrelevant for a 10-minute window, but it matters for bookings in Phase 2.
- **Firestore quota.** If a daily Spark quota is exceeded, Firestore stops until the next day. Mitigation: monitor usage, keep the menu cache compact, and move to Blaze before a public launch.
- **Workers CPU limit of 10 ms.** Cache the Google access token in KV, and measure Hawk signing early.
- **Onslip webhook retries are undocumented.** The minute cron covers this.
- **Legal and GDPR.** When a customer deletes their account, their orders are anonymised, but records that Swedish bookkeeping law requires are kept. The owner must confirm the retention period.

## 5. Open decisions for the owner

**Owner answers received 2026-12-14:**
- Pay button: "Betala och beställ" / "Pay and place order".
- "reserverat" is approved.
- The answer window is 10 minutes. The POS must chime when a new order arrives; Onslip does this already, and gate G3 checks it.
- The app is in Swedish by default and English can be chosen in Settings.
- "Ready for pickup" is wanted.
- Payment must be certain before the order reaches the POS. The current design already does this: the order is sent to Onslip only after Viva confirms the hold (`authorized`), and a declined card, missing funds or a failed authentication all stop the order before the POS. The only failure still possible after that is a capture failing on an amount that is already held, which is rare (A6).
- Table booking: no charge for now.
- 13-month retention is approved.
- About 600 orders per day on the free plan is enough.

The original list of open decisions follows. Every item above is now closed. Still open: who receives `capture_failed` alerts and how (item 4).

1. Booking charge: none, a deposit, or a no-show fee. Also the amount and the cancellation rule. (Phase 2)
2. Answer window: is 10 minutes the right default?
3. Whether the shop wants the "Ready for pickup" step. It needs staff to mark orders shipped in the POS.
4. Who at the shop gets `capture_failed` alerts, and how.
5. Approving the UX wording ("reserverat" and "Pay and place order").
6. Retention period, to be confirmed with the accountant (A10).
7. Whether to accept a cap of about 600 orders per day on the free Firestore plan. Above that, move to Blaze.

## 6. Next actions (owner)

1. Email api@onslip.com to ask for a developer account on the test realm. Send the questions in `research/onslip-viva-spike.md` §9.
2. Create a Viva **demo** account and enable "pre-auth captures via API" there.
3. Check in Onslip Backoffice that the live realm can enable take-out orders. **Do not enable it yet.**
4. Create a Firebase project on the Spark plan **without** adding billing, and a Cloudflare account on the free plan.
