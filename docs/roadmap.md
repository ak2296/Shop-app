# Twins App: Implementation Roadmap

Date: 2026-12-14.
This plan is built on `architecture-decision.md`. Rule 1 applies in every phase: **no writes to the live POS, and no real payments, until Phase 7 go-live, which the owner approves explicitly.**

Phases are ordered by risk: the riskiest unknowns are tested first. Each phase ends with an exit check that QA signs off.

---

## Phase 0: Accounts and access (owner, in parallel with Phase 1)
1. Onslip: request a developer account on `test.onslip360.com` from api@onslip.com. Send the questions in `research/onslip-viva-spike.md` §9.
2. Viva: create a **demo** account, enable "pre-auth captures via API", and create Smart Checkout credentials. Send the Viva questions in §9.
3. Onslip live realm: confirm `take-out-orders` can be enabled (gate G4). Generate a **read-only** API key for menu reads.
4. Firebase: create a project on Spark, with no billing. Enable Google and Email/Password sign-in.
5. Cloudflare: create a free account.
6. GitHub: create a private repository and push the local repository.

**Exit:** test-realm access, Viva demo credentials and the live read-only key exist and are stored only in `.dev.vars` and Worker secrets. Nothing is pasted into chat or committed.

## Phase 1: Planning documents (this phase, done)
These are in `docs/`: the architecture decision record, the folder structure, the database schema, the UX spec, the test strategy and this roadmap.

## Phase 2: Integration spike (gates G1 to G3). Blocked on Phase 0
This phase uses throwaway scripts in `worker/` against the sandboxes only.
1. Build the outbound guard (D5) first, with its unit tests. Every later call goes through it. This guard denies by default and allowlists hosts. A test fails the build if any code calls `fetch` directly instead of through the guard.
   - Check that `@onslip/onslip-360-web-api` accepts a custom `fetch`. If it does not, write a small Hawk client on top of `@onslip/hawk`, so that all Onslip traffic still goes through the guard.
   - Any dev-only fault switch (used to simulate failures in tests E3 and E6) must not exist in `prod`. The configuration lint checks this.
2. Read the Onslip test realm: products, groups, button maps and take-out status.
3. Viva demo: create a pre-authorization order, pay with a test card, capture it. Repeat and void instead. Record whether webhook 1796 fires for the hold. **(G1)**
4. Onslip test realm: create a hidden custom payment method. Create a `requested` take-out order that carries a prepayment. Accept it on the test POS and check that no terminal opens and that the receipt is correct. **(G2)**
5. Register the `orders` webhook and confirm that `active` and `cancelled` arrive, with a valid Hawk signature. **(G3)**
6. Measure Worker CPU for Hawk signing and for the Google token.

**Exit:** G1, G2 and G3 pass, or the fallback in the ADR is chosen. Record the recorded sandbox responses as test fixtures. **Go/no-go decision is made with the owner.**

## Phase 3: Backend core
1. Worker skeleton with `dev` and `prod` environments, secrets and a CI configuration check (the Rule 1 lint).
2. Firebase ID token verification.
3. Firestore REST client and security rules, with rules tests on the emulator.
4. Menu sync from Onslip into Firestore, run by cron.
5. The order state machine, the event log and idempotency.
6. Viva and Onslip webhook handlers: dedupe through `webhook_inbox`, verify signatures.
7. Payment endpoints: create a checkout, check status.
8. Capture on accept, and void on reject or expiry.
9. The every-minute reconcile cron.
10. Push notifications through FCM HTTP v1.

**Exit:** the Worker unit and contract tests pass. A scripted end-to-end run against both sandboxes covers the happy path, reject, expiry, a duplicate webhook and a missed webhook.

## Phase 4: App MVP (order ahead and pickup)
1. Flutter project, theme, routing, and Swedish/English localisation with the selector in Settings.
2. Authentication: Google and email (with verification), the account screen, and account deletion.
3. Menu: groups, products, options and sold-out state, read from the Firestore cache. Shop closed and paused states.
4. Cart and checkout: Viva Smart Checkout in a Custom Tab, returning through an App Link.
5. Live order status screen covering every state and money message in the UX spec, plus push notifications.
6. Order history and reorder.

**Exit:** widget and golden tests pass in both languages. The integration test passes against the dev Worker. The accessibility checklist in the UX spec is met.

## Phase 5: Sandbox end-to-end and hardening
1. Every scenario in `test-strategy.md`:
   - the customer closes the checkout
   - the network drops in the middle of payment
   - the app is killed while waiting
   - capture fails
2. Check quotas (Firestore writes and Workers requests) under a simulated busy day.
3. Security review of the Worker, the rules and secret handling.
4. Walk through it with the owner on a real Android phone, against the sandbox.

**Exit:** QA sign-off. The owner approves the flow and the wording.

## Phase 6: Store readiness
1. Privacy policy and terms (including retention under bookkeeping law), and the Play Store listing in Swedish and English.
2. App signing (the keystore is kept out of git), and a Play Console internal testing track.
3. Monitoring: Worker logs, a `capture_failed` alert to the shop, and Firestore usage.

**Exit:** the internal test build runs against the sandbox.

## Phase 7: Go-live (needs the owner's explicit written approval)
Do these in order. Each step is reversible.

1. In Onslip Backoffice, create the hidden payment method on the live realm, enable `take-out-orders`, and register the live webhook.
2. Create Viva production credentials and store them as Worker secrets.
3. Replace the live Onslip key with one that has `edit-orders`.
4. Brief staff: what an app order looks like at the POS, and that they accept or reject it.
5. Set `LIVE_WRITES_ENABLED="true"` in the `prod` Worker **only**.
6. Run one real test order for a small amount with the owner present. Accept it, check the receipt, check the capture in Viva.
7. Run one real test order and reject it. Check that the hold is released.
8. Release to a small group, then to everyone on the Play Store.

**Rollback:** unset `LIVE_WRITES_ENABLED`. The app shows "ordering paused", and no further writes reach the POS.

## Phase 8 and later (not scheduled)
- Table booking with an optional deposit or no-show fee (schema already reserved).
- iOS, which needs Sign in with Apple.
- More shops through an Onslip partnership: shop picker, OAuth (PKCE) to the Onslip realm of each shop.
- Move to the Firebase Blaze plan if usage grows.

## Dependencies at a glance
- Phase 2 needs Phase 0 accounts.
- Phase 3 needs Phase 2 to pass (G1 to G3).
- Phase 4 can start its UI work alongside Phase 3, using mock data. Wiring the real data needs Phase 3.
- Phase 7 needs Phases 5 and 6, gate G4, and the owner's approval.
