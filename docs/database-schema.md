# Twins App: Database Schema (Firestore)

Status: planning document, no code exists yet. Builds on D1 to D10 and `docs/research/onslip-viva-spike.md`. Folder layout is in `docs/folder-structure.md`.

## 1. Principles

- Firestore on the free Spark plan is the only database. The Worker reads and writes it through the REST API using a service account, which bypasses security rules. The rules exist only to limit what the app can do.
- Everything is under `shops/{shopId}/...`, except user data, which belongs to a person and not a shop (`users/{uid}`).
- Money is stored as integers in minor units (öre for SEK) plus a currency code. Never floating point. Onslip prices are decimal and are converted once when the menu is synced.
- Times are Firestore timestamps (UTC). The app formats them for display.
- Order and payment writes are server-only. The app learns about money through a small summary on the order document.
- A "server" writer always means the Worker.

## 2. Collection map

```
users/{uid}
users/{uid}/devices/{installId}

shops/{shopId}                           public shop record
shops/{shopId}/private/config            server-only shop configuration
shops/{shopId}/menu/current              cached menu (one document)
shops/{shopId}/orders/{orderRef}
shops/{shopId}/orders/{orderRef}/events/{eventId}
shops/{shopId}/payments/{vivaOrderCode}
shops/{shopId}/webhookInbox/{inboxId}
shops/{shopId}/alerts/{alertId}
shops/{shopId}/bookings/{bookingId}      PHASE 2, reserved
```

Worker-side KV (not Firestore): the Google access token (about 1 hour), the Viva access token, and a compact copy of each shop's menu for pricing (`menu:{shopId}`), plus last menu sync hash and time. KV on the free plan allows 1,000 writes per day, which is plenty at one write per 15 minutes per shop at most.

## 3. Collections in detail

### 3.1 `users/{uid}`

Writer: the app (own document), the server (deletion marker). The id is the Firebase Auth uid.

| Field | Type | Notes |
|---|---|---|
| displayName | string | Optional, shown to staff on the order |
| locale | string | `sv` or `en`, used for push text |
| notifyOrderUpdates | bool | Default true |
| createdAt | timestamp | |
| deletedAt | timestamp or absent | Set by the server at the start of deletion |

Email address is not stored here. The server reads it from the verified ID token when it needs it, which avoids a second copy of personal data.

Example:
```json
{ "displayName": "Anna", "locale": "sv", "notifyOrderUpdates": true, "createdAt": "2026-12-14T09:00:00Z" }
```

### 3.2 `users/{uid}/devices/{installId}` (FCM tokens)

Writer: the app. The id is a random install id kept on the device, so one device has one document and token refreshes overwrite it.

| Field | Type | Notes |
|---|---|---|
| token | string | FCM registration token |
| platform | string | `android` |
| updatedAt | timestamp | The server prunes tokens older than 60 days or reported as unregistered |

### 3.3 `shops/{shopId}` (public record)

Writer: server. The owner can edit `paused` and the display fields in the Firebase console.

| Field | Type | Notes |
|---|---|---|
| name | string | Shown in the app top bar |
| currency | string | `SEK` |
| languages | array of string | `["sv","en"]` |
| paused | bool | Manual override. True means no new orders |
| onslipOpen | bool | Mirrors Onslip `take-out-status.open`. The server updates it only when it changes |
| acceptingOrders | bool | Computed: `!paused && onslipOpen`. This is what the app reads |
| openingHoursText | string | Free text for display. Onslip has no opening-hours resource, so the owner maintains it |
| acceptWindowSec | number | Copy of the config value so the app can show "answer expected within 10 minutes" |
| phase2 | map | Reserved: `{ "bookingEnabled": false }` |

### 3.4 `shops/{shopId}/private/config`

Writer: server or the owner through the console. No client access at all.

| Field | Type | Notes |
|---|---|---|
| onslipRealm | string | Realm alias. The matching API key is looked up by realm in the Worker secret |
| onslipHost | string | `test.onslip360.com` in dev. Must agree with the environment, or the Worker refuses to start |
| onslipLocationId | number | Take-out location |
| onslipButtonMapId | number | Menu to sync. Optional: falls back to the location's take-out button map |
| hiddenPaymentMethodId | number | Onslip hidden method "Twins app (Viva online)" |
| acceptWindowSec | number | Default 600 |
| vivaMerchantRef | string | Which Viva credentials to use (reserved for per-shop Viva accounts) |
| vivaSourceCode | string | Smart Checkout payment source code |

### 3.5 `shops/{shopId}/menu/current` (menu cache)

Writer: server (menu sync). Readers: signed-in app users. One document holds the whole menu, because a read costs one unit per document regardless of size, so the app pays one read per open, and the sync writes at most one document per change. The size limit is 1 MiB, which allows several hundred products. If the menu ever passes about 700 KB, split into one document per group.

| Field | Type | Notes |
|---|---|---|
| version | string | Hash of the content. The sync skips the write if unchanged |
| syncedAt | timestamp | Updated only when content changes. Last-checked time stays in KV |
| currency | string | |
| groups | array of map | `{ id, name, sort, productIds[] }` |
| products | array of map | `{ id, name, description, priceMinor, vatRate, groupId, sort, imageUrl, soldOut, modifierGroupIds[] }` |
| modifierGroups | array of map | `{ id, name, minSelect, maxSelect, options: [{ id, name, priceDeltaMinor }] }` |

Notes: `soldOut` is derived from Onslip stock balances if the stock endpoint works (unknown in the spike). Until then it is false for all products, and staff handle sold-out items at the POS (the order is rejected, see the state machine). Modifiers depend on how Onslip models them (also unknown). The structure is reserved and may be empty at first. Product text is single-language as stored in Onslip. A later translation overlay can be added to the shop record.

Example (shortened):
```json
{ "version": "a91f...", "currency": "SEK",
  "groups": [{ "id": "g12", "name": "Coffee", "sort": 1, "productIds": ["p101"] }],
  "products": [{ "id": "p101", "name": "Cappuccino", "priceMinor": 4500, "vatRate": 0.12,
                 "groupId": "g12", "sort": 1, "soldOut": false, "modifierGroupIds": ["m1"] }],
  "modifierGroups": [{ "id": "m1", "name": "Milk", "minSelect": 0, "maxSelect": 1,
                       "options": [{ "id": "o1", "name": "Oat", "priceDeltaMinor": 700 }] }] }
```

### 3.6 Carts: client-side only (decision)

The cart lives on the device (`shared_preferences`, keyed by shop id) and never in Firestore.

Why: (1) it saves writes, since every add or remove would otherwise be a write, and writes are the scarcest quota; (2) a cart is private and temporary, and only one phone is used per order in phase 1; (3) the Worker never trusts cart contents anyway, because it re-prices every order from its own menu copy when the order is created. Cost: no cart sync between devices, and a reinstall loses the cart. Both are acceptable. The cart stores product ids, option ids, quantities and notes, never prices. Prices are displayed from the current menu. If the menu changed since the item was added, the app shows the new price and checkout re-prices.

### 3.7 `shops/{shopId}/orders/{orderRef}`

Writer: server only. Document id is the order reference: a 13-digit millisecond timestamp plus a UUID, as Onslip requires (at least 24 characters). The app generates it so a retried request is idempotent (the create fails harmlessly if the document exists). The Worker checks the format and that the timestamp is within a few minutes of now. Confirm with Onslip that the combined string is accepted exactly as concatenated.

| Field | Type | Notes |
|---|---|---|
| shopId | string | Repeated so collection group queries and rules can use it |
| userId | string or null | Null after account deletion (anonymised) |
| status | string | One of the states in section 6 |
| closedReason | string or absent | Set with `voided`: `rejected`, `expired`, `queue_failed`. The app uses it to show the correct customer wording |
| createdAt, updatedAt | timestamp | |
| acceptDeadline | timestamp or absent | Set when queued: now plus accept window. The cron job queries on it |
| items | array of map | Snapshot: `{ productId, name, qty, unitPriceMinor, vatRate, modifiers: [{ id, name, priceDeltaMinor }], note, lineTotalMinor }` |
| totalMinor | number | Server-computed |
| vatTotalMinor | number | Server-computed |
| currency | string | |
| pickupAt | timestamp or absent | Optional pickup time, sent to Onslip as `end-date` |
| customerName | string or absent | From profile, for the POS. Removed on anonymisation |
| displayNumber | string or absent | Number staff and customer see ("214"). Taken from the Onslip order once created, if it exposes one (to verify). Otherwise a short code from the reference |
| onslipOrderId | number or absent | |
| onslipState | string or absent | Last Onslip state seen: `requested`, `active`, `shipped`, `fulfilled`, `cancelled` |
| payment | map | Client-visible summary: `{ state: held / captured / released / failed, amountMinor }`. Never contains Viva ids |
| failure | map or absent | `{ code, messageKey }` for payment_failed |
| locale | string | For push text |
| anonymisedAt | timestamp or absent | |

Example:
```json
{ "shopId": "twins", "userId": "uid_7Hk2", "status": "queued",
  "createdAt": "2026-12-14T10:00:00Z", "updatedAt": "2026-12-14T10:00:21Z",
  "acceptDeadline": "2026-12-14T10:10:21Z",
  "items": [{ "productId": "p101", "name": "Cappuccino", "qty": 2, "unitPriceMinor": 4500, "vatRate": 0.12,
              "modifiers": [{ "id": "o1", "name": "Oat", "priceDeltaMinor": 700 }], "note": "", "lineTotalMinor": 10400 }],
  "totalMinor": 10400, "vatTotalMinor": 1114, "currency": "SEK",
  "onslipOrderId": 88231, "onslipState": "requested",
  "payment": { "state": "held", "amountMinor": 10400 }, "locale": "sv" }
```

### 3.8 `shops/{shopId}/orders/{orderRef}/events/{eventId}`

Append-only log. Writer: server, inside the same commit as the transition. Nothing is ever updated or deleted by code except the retention cleanup.

Document id: for a status change, `t_<toStatus>` (an order enters each status at most once, so creating the document with "must not exist" makes the transition idempotent). For other events: `e_<timestampMs>_<short random>`.

| Field | Type | Notes |
|---|---|---|
| at | timestamp | |
| type | string | `transition`, `webhook`, `external_call`, `error`, `alert` |
| from, to | string or absent | For transitions |
| trigger | string | `client_request`, `viva_webhook`, `onslip_webhook`, `cron_reconcile`, `cron_expire`, `system` |
| sourceId | string or absent | Inbox document id that caused it |
| detail | map | Small: ids, Viva or Onslip status codes, error text. No card data |

Example: `{ "at": "...", "type": "transition", "from": "queued", "to": "accepted", "trigger": "onslip_webhook", "sourceId": "onslip_9c1e...", "detail": { "onslipState": "active" } }`

### 3.9 `shops/{shopId}/payments/{vivaOrderCode}`

Writer: server only. Id is the Viva order code returned when the Smart Checkout order is created. This makes webhook and return lookups direct. The Viva transaction id is a field, indexed automatically for equality lookups.

| Field | Type | Notes |
|---|---|---|
| orderRef | string | Link back. For phase 2 a booking uses `bookingRef` instead |
| purpose | string | `order` now, `booking_deposit` or `booking_noshow` in phase 2 |
| userId | string or null | Anonymised together with the order |
| amountMinor, currency | number, string | |
| state | string | `created`, `authorized`, `captured`, `voided`, `failed`, `capture_failed` |
| vivaTransactionId | string or absent | Hold (pre-auth) transaction |
| captureTransactionId | string or absent | |
| voidTransactionId | string or absent | |
| captureAttemptedAt | timestamp or absent | Written before calling Viva, so a crash can be resolved by asking Viva for the transaction before retrying |
| captureAttempts | number | |
| lastError | map or absent | `{ at, code, message }` |
| createdAt, updatedAt | timestamp | |

Example: `{ "orderRef": "1765706400000b6f...", "purpose": "order", "amountMinor": 10400, "currency": "SEK", "state": "authorized", "vivaTransactionId": "3f0a...", "captureAttempts": 0 }`

No card data is ever stored. Viva handles all of it.

### 3.10 `shops/{shopId}/webhookInbox/{inboxId}`

Writer: server only. Every inbound webhook is stored raw before any processing (D7).

The document id is `<source>_<dedupeKey>`, created with the "must not exist" condition. A duplicate delivery fails that create, which is the dedupe, at no extra write. Dedupe key: for Viva, the message id if the payload has one, otherwise `EventTypeId` plus transaction id. For Onslip, the SHA-256 of the raw body (no stable event id is documented). Business idempotency does not rely on this: the state machine ignores a transition to a status already reached.

| Field | Type | Notes |
|---|---|---|
| source | string | `viva` or `onslip` |
| receivedAt | timestamp | |
| verified | bool | Hawk verified for Onslip. For Viva, the handshake and the shape checks passed |
| rawBody | string | Exact bytes received, as text |
| headers | map | Selected headers only. The `authorization` header is removed |
| status | string | `received`, `processed`, `ignored`, `error` |
| processedAt | timestamp or absent | |
| orderRef | string or absent | |
| error | string or absent | |
| expireAt | timestamp | `receivedAt` plus 30 days. The cleanup job deletes after this |

The cron job re-processes inbox items still in `received` or `error` for more than one minute. So a crash after storing but before processing loses nothing. Webhook URLs carry the shop id (`/webhooks/viva/:shopId`), which solves routing.

Raw payloads can hold personal data (names, email, masked card digits), hence the short 30-day retention.

### 3.11 `shops/{shopId}/alerts/{alertId}`

Writer: server. The staff alert required by D4 for `capture_failed` and for voids that keep failing. Fields: `type`, `orderRef`, `createdAt`, `message`, `ackedAt`. The delivery channel (FCM to the owner's phone, email, or a message app) is not decided. See risk S5.

### 3.12 `shops/{shopId}/bookings/{bookingId}` (PHASE 2, reserved)

Writer: server (the Worker validates slots and handles deposits). Reserved shape, not built in phase 1:

| Field | Type |
|---|---|
| userId | string or null |
| status | `requested`, `confirmed`, `declined`, `cancelled_by_user`, `cancelled_by_shop`, `completed`, `no_show` |
| startsAt | timestamp |
| partySize | number |
| note | string |
| policySnapshot | map (cancellation window, fee) |
| paymentId | string or absent (a document in `payments` with `purpose` set) |
| createdAt, updatedAt | timestamp |

Booking config (slots, deposit amount, fee) goes in `shops/{shopId}/private/bookingConfig`. For a no-show fee, the same pre-auth and capture mechanism applies. The hold duration then matters (a hold may not last until the booking date). The spike says Viva does not state the duration. This needs a decision when phase 2 starts, probably saving the card instead of a hold. Not decided here.

## 4. Indexes (`firestore.indexes.json`)

All server queries run as collection group queries so one query covers every shop (this keeps the Worker under its subrequest limit).

| Scope | Fields | Used for |
|---|---|---|
| Collection group `orders` | `userId` ASC, `createdAt` DESC | My orders list in the app |
| Collection group `orders` | `userId` ASC, `status` ASC | Account deletion check: any order in progress? |
| Collection group `orders` | `status` ASC, `acceptDeadline` ASC | Cron expiry of queued orders |
| Collection group `orders` | `status` ASC, `updatedAt` ASC | Cron reconcile of stale orders in non-final states |
| Collection group `webhookInbox` | `status` ASC, `receivedAt` ASC | Re-processing unfinished inbox items |
| Collection group `webhookInbox` | single field `expireAt` ASC (field override) | Retention cleanup |
| Collection group `bookings` (phase 2) | `userId` ASC, `startsAt` ASC | My bookings |

Single-field indexes are automatic for everything else (for example lookup of a payment by `vivaTransactionId`). The Spark plan allows enough composite indexes for this list.

## 5. Security rules summary (`firestore.rules`)

Rules version 2. Default is deny. All server writes bypass the rules, so they only need to be right for the app.

| Path | Read | Write |
|---|---|---|
| `users/{uid}` | Signed in and `uid` matches | Signed in and `uid` matches. Only the fields displayName, locale, notifyOrderUpdates, createdAt on create. No delete (deletion goes through the Worker) |
| `users/{uid}/devices/{id}` | Own uid | Own uid. Only token, platform, updatedAt. Token size limited |
| `shops/{shopId}` | Signed in | Never |
| `shops/{shopId}/private/**` | Never | Never |
| `shops/{shopId}/menu/**` | Signed in | Never |
| `shops/{shopId}/orders/{id}` (also via collection group `{path=**}/orders/{id}`) | Signed in and `resource.data.userId == request.auth.uid` | Never |
| `.../orders/{id}/events/**` | Never | Never |
| `shops/{shopId}/payments/**` | Never | Never |
| `shops/{shopId}/webhookInbox/**` | Never | Never |
| `shops/{shopId}/alerts/**` | Never | Never |
| `shops/{shopId}/bookings/**` (phase 2) | Add `userId == uid` read rule when built. Until then denied | Never |

Notes:
- The menu read rule requires sign-in because UX spec section 5 says login is required. Allowing signed-out browsing later means changing two lines.
- Collection group queries only work if the rules have the `{path=**}/orders/{orderId}` match, and the app's query must filter by `userId` so the rule can be proven true.
- Rules tests (`firebase/test/rules.test.ts`) must show: a user cannot read another user's order, cannot write any order, cannot read `private`, `payments` or `webhookInbox`, and cannot write `shops` or `menu`.

## 6. Order state machine

Statuses: `payment_pending`, `authorized`, `queued`, `accepted`, `captured`, `ready`, `completed`, `payment_failed`, `rejected`, `expired`, `voided`, `capture_failed`.

`draft` from D4 is not stored. It is the cart on the device, and an order document appears only when the Worker creates it as `payment_pending`. This saves one write per order and means a half-finished checkout leaves nothing behind.

How a transition is applied (idempotency): the Worker reads the order, checks the transition is allowed from the current status, then sends one Firestore commit that updates the order (conditioned on its last update time), creates the event document `t_<toStatus>` (must not exist), and updates the payment document. If another worker run got there first the commit fails and the code re-reads and re-decides. Outside calls (Viva, Onslip) happen before the commit, and are themselves safe to repeat: Onslip create uses the order reference (on a conflict, fetch the existing order), Viva capture and void first check the transaction's current state at Viva.

| # | From | To | Trigger | Side effects |
|---|---|---|---|---|
| 1 | (none) | `payment_pending` | `POST /orders` from a signed-in user with a verified email, shop accepting orders | Validate reference, re-price from menu copy, create order and payment documents, create Viva Smart Checkout order with pre-auth, return checkout URL |
| 2 | `payment_pending` | `authorized` | Viva event 1796 for the order code, or a reconcile lookup of the Viva order (needed because it is unknown whether 1796 fires for a pre-auth) | Check amount and order code match, store hold transaction id, set payment state `authorized` |
| 3 | `payment_pending` | `payment_failed` | Viva 1798, or cron finds Viva order failed or abandoned for more than 15 minutes | Set `failure`, push "payment did not go through". Nothing to void |
| 4 | `authorized` | `queued` | Immediately after 2, same handler | Create Onslip order (`take-out`, `requested`, `order-reference`, items, `end-date`), store `onslipOrderId`, set `acceptDeadline`, push to staff happens in the POS |
| 5 | `authorized` | `voided` (`closedReason=queue_failed`) | Onslip create fails permanently (4xx) or keeps failing for 2 minutes | Void the hold, push "shop could not take your order" |
| 6 | `queued` | `accepted` | Onslip webhook shows `active`, or reconcile sees it | Set `onslipState`, then attempt capture (row 7). Push "accepted" |
| 7 | `accepted` | `captured` | Capture succeeds at Viva | Store capture transaction id, record the prepaid payment on the Onslip order using the hidden method and the Viva transaction id as `payment-reference` (timing depends on spike gates 2 and the untested "payments on requested orders" question) |
| 8 | `accepted` | `capture_failed` | Capture fails after 3 attempts over 3 minutes | Create alert for staff, push the customer a neutral message. Needs manual action: retry from the cron every 10 minutes for 24 hours, then leave for staff |
| 9 | `capture_failed` | `captured` | A later capture retry succeeds | As row 7 |
| 10 | `queued` | `rejected` | Onslip webhook shows `cancelled` | Set `onslipState`, push "shop could not take your order", then row 12 |
| 11 | `queued` | `expired` | Cron: `now > acceptDeadline` and still `queued` | First re-read the Onslip order. If it is already `active`, follow row 6 instead. Otherwise cancel the Onslip order, then row 12 |
| 12 | `rejected` or `expired` | `voided` | Right after 10 or 11 | Void the hold at Viva. Set payment state `voided`, order `closedReason`. If void fails: stays `rejected` or `expired`, retried by cron, staff alert after 5 failures. Never captured |
| 13 | `captured` | `ready` | Onslip webhook shows `shipped` | Push "ready for pickup". Skipped if the POS never signals it |
| 14 | `captured` or `ready` | `completed` | Onslip webhook shows `fulfilled`. If the POS gives no signal, cron completes the order a configurable time after capture | Final push optional |
| 15 | `accepted` or `capture_failed` | `voided` (`closedReason=cancelled_by_shop`) | Onslip webhook shows `cancelled` after acceptance, before capture succeeded | Void the hold, push "the shop cancelled your order, you were not charged". Added by ADR A5 |
| 16 | `captured` or `ready` | `refunded` (`closedReason=cancelled_by_shop`) | Onslip webhook shows `cancelled` after capture | Void the Viva transaction if it is the same day, otherwise refund it. Set payment state `refunded`. Push "the shop cancelled your order. Your money is being returned" (a refund can take a few banking days, a void is instant). Staff alert if it fails. Added by ADR A5 |

The status list above also includes `refunded`, and `closedReason` also includes `cancelled_by_shop`. Payment `state` also includes `refunded`. Each of these rows costs about 3 writes and happens rarely, so the write estimate in section 7 is unchanged.

Observed Onslip state always updates `onslipState`, even when the status cannot move yet. Example: a `shipped` signal that arrives while capture is retrying is stored, and the status catches up once capture succeeds. A webhook can never move an order backwards.

Terminal statuses: `payment_failed`, `voided`, `completed`, and `capture_failed` after the retry period. Customer wording comes from UX spec section 7: `rejected`, `expired` and `voided` all map to the "Rejected" or "Expired" screens through `closedReason`.

## 7. Write volume against the Spark limits

Spark daily limits: 20,000 writes, 20,000 deletes, 50,000 reads, 1 GiB stored. Going over a quota switches Firestore off until the next day, so this has to stay well inside.

Writes for one successful order:

| Item | Writes |
|---|---|
| Order document: create plus 6 status updates, plus about 2 for attempt markers and `onslipState` updates | 9 |
| Events: one per transition (8, counting `payment_pending`) | 8 |
| Payment document: create, authorize, capture | 3 |
| Webhook inbox: about 3 from Viva and 5 from Onslip (every state change, plus staff edits) | 8 |
| Total | about 28, plan on 30 |

A busy day of 300 orders: 300 x 30 = 9,000 writes. Add device tokens and profiles (about 300), menu changes (about 20), alerts and retries (about 100): about 9,500 writes, 48% of the limit. A day with twice the volume (600 orders) reaches about 19,000, which is the edge. Failed or rejected orders cost less, as they stop early.

Reads on that day: clients listening to their order about 4,000, menu opens about 1,500, cron queries (1,440 ticks, 1 to 3 queries each) about 3,000, Worker reads during transitions about 4,500. Total about 13,000 of 50,000.

Deletes: the cleanup job removes inbox documents after 30 days, about 2,400 per day at this volume, well under 20,000.

What keeps this safe:
- Menu sync writes only when the content hash changes. Naive "write every 15 minutes" would be 96 writes per day per shop for nothing. Sync status lives in KV.
- The shop document is written only when `onslipOpen` changes.
- The cart is client-side (no writes).
- Dedupe uses the document id (no extra write).
- If volume grows past about 500 orders a day, the first saving is to stop writing event documents for webhook receipt and to put the event log into an array field on the order. That saves about 8 writes per order. Beyond that, move to the Blaze plan.

Storage is the long-term limit, not writes. Estimate: about 7 to 10 KB per order of persistent data (order, events, payment, with index overhead). At 100 orders a day that is about 0.3 GiB per year. At 300 a day it is about 1 GiB per year. See retention below.

## 8. Account deletion and retention (GDPR)

Deletion flow (the app calls `DELETE /account` after the user re-authenticates):

1. The Worker checks the ID token is recent (signed in within the last few minutes).
2. It refuses if the user has an order in `payment_pending`, `authorized`, `queued`, `accepted`, `captured`, `ready` or `capture_failed` (matches UX spec section 5, with the message about orders in progress).
3. It sets `users/{uid}.deletedAt`, then for each of the user's orders: sets `userId` to null, removes `customerName`, sets `anonymisedAt`. The same for the matching payment documents.
4. It deletes `users/{uid}`, its `devices`, and the Firebase Auth account (through the Identity Toolkit admin API).
5. Cost: one write per order of that user. A typical user has fewer than 50.

What is kept and why:

| Data | Kept after deletion | Retention |
|---|---|---|
| Order items, amounts, VAT, timestamps, status | Yes, anonymised | See owner decision below |
| Payment document (amounts, Viva transaction ids) | Yes, anonymised | Same |
| Event logs | Yes, with the order | Same |
| Webhook inbox raw payloads | Deleted after 30 days anyway | 30 days. May hold personal data, so not kept longer |
| Profile, FCM tokens, auth account | Deleted | Immediately |

**FLAG FOR OWNER (needs a decision, not a technical choice):**
- Swedish bookkeeping law (Bokföringslagen) generally requires accounting records, including the basis for each sale, to be kept for 7 years after the end of the financial year. The owner or their accountant must confirm what applies and which system is the legal record. The sales record already exists in Onslip (the POS) and the payment record at Viva. If those are the official records, the Firestore copy may be deletable earlier, which also solves the storage limit. If Firestore must hold the record for 7 years, the 1 GiB limit becomes a real constraint (see section 7) and an export to cheap storage is needed.
- Suggested default until the owner decides: keep anonymised orders, payments and events for 13 months in Firestore, then export a compact anonymised summary (monthly file) for the owner and delete the documents. This is a proposal only.
- The privacy page and the deletion page (a Google Play requirement) must state what is kept and why, in plain words. Orders can be anonymised only if no legal duty requires keeping the person's identity on the record. The owner must confirm.
- Fake-order tracing (the reason login is required) ends when the account is deleted, because the link between order and person is removed. Confirm this is acceptable.

## 9. Example of one order's event log

```
t_payment_pending   client_request   order created, Viva order 5731...
t_authorized        viva_webhook     inbox viva_1796_3f0a...
t_queued            system           Onslip order 88231 created
t_accepted          onslip_webhook   Onslip state active
t_captured          system           capture txn 91bc...
t_ready             onslip_webhook   shipped
t_completed         onslip_webhook   fulfilled
```

## 10. Open items this schema depends on (from the spike)

These can change fields above. None is guessed here.
- Whether Viva fires 1796 for a pre-auth (row 2 has a reconcile fallback).
- Whether an Onslip order in `requested` may carry `payments` (decides row 7 timing).
- Whether a hidden payment method avoids opening the terminal.
- Whether Onslip webhooks report `active` and `cancelled`, and how they sign and retry.
- Whether Onslip exposes an order number for `displayNumber`.
- Stock and modifier endpoints (decide `soldOut` and `modifierGroups`).
- Viva hold duration (only matters for phase 2 deposits).

## 11. Risks and gaps found in D1 to D10

None of these were silently changed.

- **S1, capture happens after staff accept (D4).** Between `accepted` and `captured` the kitchen may already be making the order. If capture fails (`capture_failed`), the shop has given food away for unpaid money. The window is small but real. Mitigation: staff alert, retries, and the owner accepting that residual risk. Please confirm with the owner.
- **S2, no path for cancellation after acceptance (D4).** The state machine does not say what happens if staff cancel in Onslip after `accepted` or `captured` (customer no-show, kitchen cannot make it). That needs a refund or reversal transition. Suggest adding `cancelled_after_accept` with a Viva refund and a customer message. Not built until the project lead decides.
- **S3, `voided` as an order status (D4).** The customer-facing states are rejected and expired, so `voided` is really a payment fact. This schema keeps D4's statuses and adds `closedReason` so the app can show the right wording. A cleaner model is to keep `rejected` and `expired` as the final order statuses and record voiding in `payment.state`. Simple to switch now, painful later.
- **S4, extra edge added.** Row 5 (`authorized` to `voided` when Onslip order creation fails) is not in D4 but is necessary: otherwise a hold would sit until it lapses.
- **S5, staff alert channel is undecided (D4).** `capture_failed` and repeated void failures need a delivery channel. Options: FCM to the owner's phone (a second app role), email, or a message app webhook. This is a product decision. The schema holds alerts either way.
- **S6, order reference (D4).** The spike says the reference is "a 13-digit ms timestamp plus a UUID" (at least 24 characters). Confirm the exact accepted format. Treat the client-generated reference as untrusted input: validate and rate limit.
- **S7, Spark has no safety net (D3).** At the quota the database stops, so orders stop for the rest of the day. The estimate leaves about 2x headroom. A usage alarm is worth building (Worker counts writes in KV, alert at 70 percent). Moving to Blaze later is simple but needs a billing account and starts to cost money past the free allowance.
- **S8, email verification freshness (D6).** The Worker checks `email_verified` in the ID token. The token only updates after a refresh, so the app must force a token refresh after the user verifies. Otherwise users who just verified get blocked at payment.
- **S9, `private/config` holds a host field (D5, D8).** The Worker cross-checks `onslipHost` against the environment, so a dev Worker can never be pointed at a live realm by editing a document. The allowlist in the Worker code remains the real guard.
