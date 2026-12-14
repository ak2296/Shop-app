# Twins App: Test Strategy

Status: plan only. No code yet. Inputs: `docs/research/onslip-viva-spike.md`, `docs/ux-spec.md` (order states).

## 0. Principles

- Rule 1 beats every other test goal. A slow or missing test is better than one real sale record or one real card hold.
- Test where it is cheapest. Most checks are pure unit tests on the Worker state machine. Few are real sandbox runs.
- Sandbox facts are unconfirmed (see the spike's open questions). Gates G1 to G4 run first. Nothing else is built on an unproven assumption.
- A test counts as passed only when its output was seen. Every manual test records date, who ran it, and a pasted result.

## 1. Rule 1: never write to live Onslip, never create real Viva payments

### 1.1 The guard design, as tested

- Dev and CI use only `test.onslip360.com` and the Viva demo hosts (`demo-accounts.vivapayments.com`, `demo-api.vivapayments.com`, `demo.vivapayments.com`).
- The Worker has exactly one outbound function that wraps `fetch`. No other code calls `fetch` directly.
- The wrapper works as an allowlist first, then a method rule:
  - Unknown host: refuse, whatever the method.
  - Sandbox host: allow any method.
  - Production host (live Onslip API host, `accounts.vivapayments.com`, `api.vivapayments.com`, `www.vivapayments.com`): allow GET only. Any other method needs `LIVE_WRITES_ENABLED === "true"` (exact string).
- Note the Viva production token call is a POST. It would be refused in dev, which is correct, because dev has no production Viva credentials anyway.
- The live Onslip key is created read-only. Viva production credentials do not exist anywhere until go-live.

### 1.2 Unit tests on the wrapper (run on every commit)

- Table test: every production host times every method (GET, HEAD, OPTIONS, POST, PUT, PATCH, DELETE), with the flag unset. Expect GET to pass and the rest to throw before any network call. A mocked `fetch` must show zero calls on refusal.
- Same table with the flag set to each of: unset, `"false"`, `"TRUE"`, `"1"`, `" true"`, `true` (boolean), empty string. Only the exact string `"true"` unlocks writes. All other values stay locked.
- Sandbox hosts: every method passes with the flag unset.
- Bypass attempts that must all be refused or treated as production:
  - Lowercase and mixed-case method strings (`post`, `Post`).
  - Host in upper case, trailing dot, explicit port, `user@host` URL tricks, and look-alike hosts such as `test.onslip360.com.evil.example` or `evil.example/test.onslip360.com`.
  - A `Request` object instead of a string URL.
  - A sandbox URL answering with a redirect (301/307/308) to a production host. The wrapper must use manual redirects and re-check each hop, or refuse redirects.
  - `http://` scheme and non-standard ports.
- Per-environment allowlist (ADR A2): the dev environment's allowlist holds only the sandbox hosts. The test builds the wrapper once per environment and asserts that a production host is refused in dev for every method, including GET. The production environment allowlist holds only the production hosts, and GET only until the flag is set.
- Redirects off the allowlist (ADR A2): a mocked allowed host answers 301, 302, 307 and 308 with a `Location` on a non-allowlisted host, and on a production host. All are refused, no second request is made, and the refusal is logged. A redirect to another allowlisted host of the same environment is the only one that may pass.
- ADR A3: with the flag unset, the production Worker cannot register the Onslip webhook trigger or fetch a Viva token (both are non-GET calls to live hosts). A test asserts both calls throw.
- Fail-closed test: if a URL cannot be parsed, the wrapper throws.
- Meta test: scan Worker source for `fetch(`, `XMLHttpRequest`, `WebSocket` and direct `connect(` calls outside the wrapper file. The test fails on any hit. This is the lint rule that keeps the guard honest.
- Dependency check: the Onslip client library (`@onslip/onslip-360-web-api`) must take the wrapper as its transport. A test builds the client and asserts that a call to a production host with POST throws. If the library cannot accept a custom fetch, wrap it or write the small Hawk client ourselves. Decide this in the first Worker task, because it decides whether Rule 1 is enforceable at all.

### 1.3 Config lint (CI, blocks merge)

A small script reads `wrangler.toml`, all env files, CI workflow files and Flutter config. It fails if any of these is true:
- A production Onslip or Viva host string appears in dev or CI config.
- `LIVE_WRITES_ENABLED` appears anywhere except a clearly named production environment block that CI never deploys.
- A Viva client id or secret is set in the default or dev environment.
- The default `wrangler` environment is a production one. Production must be a named environment that is never the default, so a bare `wrangler deploy` cannot reach it.
- Two Firebase projects (ADR A1): the lint fails if the `wrangler` dev environment, the app dev flavour, `google-services.json` or `GoogleService-Info` for dev, the emulator config, or any CI file used for dev or PR builds mentions `twins-prod` (project id, bucket, or database URL). It also fails if the production environment mentions `twins-dev`. The Worker's dev service account key must be for `twins-dev` only. A unit test on the Worker config loader asserts that the project id and the Onslip/Viva hosts of one environment never mix.
- Flutter build flavours: the debug and profile flavours point only at the dev Worker URL. The release flavour pointing at the production Worker is allowed only on a release branch.

### 1.4 Secret scan

- Run `gitleaks` (free) in a pre-commit hook and in CI over the full history.
- Add custom rules: Hawk key patterns, Viva client secrets, Firebase service account JSON, and the live Onslip key id.
- Secrets live only in Worker secrets (`wrangler secret`). Flutter holds no secret. A CI step greps the built APK for the production hosts' credentials and for any string from the secret-scan rules.

### 1.5 Read-only proof of the live key (owner action, no writes)

- In Onslip Backoffice the owner checks that the live key's user has only read permissions (no `edit-orders`, no `edit-*`). Screenshot it into the go-live record.
- Do NOT prove read-only by attempting a write against live. That would risk the very thing Rule 1 forbids.
- The sandbox can show the wrapper blocks writes. The permission screenshot shows Onslip would block them too. Two independent locks.

### 1.6 Runtime tripwires

- The Worker logs every outbound call as host, method, and allowed or refused. A test asserts a refusal is logged.
- A dev smoke test run daily (cron or manual) calls a read endpoint on live Onslip, only after the owner has issued the read-only key, and checks that it returns 200. This proves reads work while no write path exists.

### 1.7 Pre-go-live checklist (all items signed off, in order)

1. G1 to G4 passed (section 4).
2. Wrapper table test and bypass tests green on the exact release commit.
3. Config lint and secret scan green on the release commit and full history.
4. Owner confirms live Onslip key permissions screenshot. Key is read-only until step 7.
5. Production Viva credentials created and stored only as production Worker secrets. Checked absent from dev.
6. One named person is told: the next step creates one real order and one real hold.
7. Only then: set `LIVE_WRITES_ENABLED="true"` in the production environment, grant the Onslip write permissions the app needs, and create the live webhook trigger.
8. Staff warned. The first live order is a deliberate low-value one placed by the owner, accepted, and voided or refunded the same day. Staff mark the Onslip sale record as a known test.
9. Rollback ready: flag back to unset (instant kill switch) and the Onslip key revoked.
10. After go-live, re-run the lint with production configured. It must pass for production and still fail for dev.

## 2. Test pyramid

Most tests are unit tests. Few are end to end. Everything below runs offline and free unless it says "sandbox".

### 2.1 Flutter app

- Unit (`flutter test`): order state parsing, mapping of server states to UI states, cart and total maths in öre (integer, no floats), opening-hours logic, validators, retry and backoff logic. All network is behind a repository interface and faked.
- Widget: every order-state screen from the UX spec (payment pending, waiting for staff, accepted, ready, rejected, expired, payment failed, capture failed). Each is tested for the visible text, enabled buttons, and the back-button behaviour. Also tested: error and empty states, offline banner, large font scale (200 percent), screen reader labels present.
- Golden: key screens in Swedish and English, at normal and large text size, light theme (and dark if the app ships dark). Goldens are generated on one pinned platform and Flutter version in CI, to avoid drift. Review diffs by eye when they change.
- Integration (`integration_test`, one Android emulator in CI or run locally): against a fake Worker, not the real one. Cover login, browse, cart, hand-off to checkout (stubbed), status screen following a scripted sequence of states, deep link return from the checkout page, and process death and restart while waiting.
- Not tested in Flutter: the Viva hosted page itself. Only the hand-off and the return.

### 2.2 Worker

- Unit, state machine: a transition table test. Every state times every event. Legal pairs produce the expected next state. Illegal pairs are rejected and change nothing. Cover all branches: payment_failed, rejected to voided, expired to voided, capture_failed. Terminal states stay terminal.
- Unit, idempotency:
  - Same webhook delivered twice gives one transition and one capture call.
  - Capture is keyed by a stable idempotency key per order. A retry after a timeout must not capture twice.
  - Void after capture is refused. Capture after void or expiry is refused.
  - Staff accept racing with expiry: exactly one wins. Test both orders of arrival.
  - Server-side time is the only expiry clock. The client's clock is never trusted.
- Unit, money: the captured amount equals the authorised amount, or the order total. Mismatch is a hard failure.
- Contract tests: record real sandbox responses once (Onslip test realm and Viva demo) and store them as fixtures with secrets stripped. Replay them against our parsers. A weekly manual re-record job detects API drift. Include recorded failures too: 401, 403, 404, 409, 429, 5xx, timeouts, malformed JSON.
- Webhook handling, both sources:
  - Onslip: valid Hawk signature accepted. Bad signature, wrong id, stale timestamp, replayed nonce, and tampered body all return an error and change nothing.
  - Viva: webhook verification handshake and event shape for 1796, 1797, 1798.
  - Dedupe: store an event id (or a hash of the body) for as long as the source can retry. Second delivery is a no-op that still returns 200 so the sender stops retrying.
  - Out of order: `shipped` before `active`, `fulfilled` before `shipped`, cancelled after a late capture event, 1796 arriving before our own record exists. Each must land in a sane state or be parked and re-applied. State never moves backwards.
  - Unknown order id: log and return 200. Do not crash and do not create an order.
- Reconcile cron: unit test the "find orders stuck longer than N minutes, ask Onslip and Viva what really happened, then move to the right state" logic with fake clocks. It must be safe to run twice at the same time.
- Cron batch limit (ADR A4): each tick processes at most 8 orders. Tests with a fake clock and counting fake `fetch`:
  - Seed 30 stuck orders. Run ticks. Each tick touches at most 8 orders and makes fewer than 50 subrequests (count every Onslip, Viva and Firestore call, worst case path per order). The backlog drains in 4 ticks, with no order processed twice in a tick and none starved (oldest first).
  - Worst case mix (every order needs an Onslip re-read plus a Viva void) still stays under 50 subrequests. If it does not, lower the batch size, not the check.
  - Two overlapping ticks do not double-process an order.
- Transition table (authority: `docs/database-schema.md` section 6, rows 1 to 16): the transition test is generated from that table, so each row has at least one test named by its row number. A row missing a test fails CI. Any pair not in the table must be rejected. Statuses used in tests are exactly the schema's: `payment_pending`, `authorized`, `queued`, `accepted`, `captured`, `ready`, `completed`, `payment_failed`, `rejected`, `expired`, `voided`, `capture_failed`, `refunded`.
- Auth on the app-facing API: missing, expired, or other-user tokens are rejected. A user can read only their own orders.

### 2.3 Firestore security rules (emulator, free)

- Run with the Firebase emulator and `@firebase/rules-unit-testing`.
- The core rule: clients can never write `orders` or `payments`. Test create, update and delete as signed-out user, signed-in owner of the order, signed-in other user, and an anonymous user. All writes denied.
- Reads: a user reads only their own orders. Cannot list all orders. Cannot read other users' payment data.
- User profile: a user writes only their own profile, only allowed fields. Cannot set a role or any server-owned field.
- Menu and shop data: public or signed-in read, no client write.
- Rules tests run in CI on every change to `firestore.rules`.
- The Worker's own writes use a service account that bypasses rules. So the Worker's data-shape is covered by Worker unit tests, not rules tests.

## 3. Sandbox end-to-end scenarios

Run on `test.onslip360.com` and Viva demo only, by hand at first, scripted where cheap. Use a debug Android build pointing at the dev Worker. For each scenario, the pass criteria cover three places: the app screen, the Firestore order state, and the Onslip and Viva dashboards.

| # | Scenario | Steps | Pass criteria |
|---|----------|-------|---------------|
| E1 | Happy path | Place order, pay on Viva demo with a test card, staff accepts in sandbox Onslip, mark shipped, fulfilled | States run authorized, queued, accepted, captured, ready, completed. Hold captured exactly once for the right amount. Onslip sale shows paid by "Twins app (Viva online)" with the Viva transaction id as reference. Terminal not opened. App shows each state within 10 seconds of the change. |
| E2 | Reject | Staff rejects | Onslip `cancelled`. Hold voided. App shows rejected and "you were not charged". No capture exists. |
| E3 | Timeout and expiry | Nobody acts for the full expiry (also run once with a shortened test value) | After expiry the order is voided and the app says expired. A late staff accept afterwards does not capture (or is clearly handled per the ADR). |
| E4 | Duplicate webhook | Replay the same Onslip webhook and the same Viva webhook 3 times each (use saved payloads) | One transition, one capture, no error, no second notification. |
| E5 | Missed webhook | Block or drop the Onslip webhook (stop the trigger), accept in Onslip | Reconcile cron moves the order to the correct state within its interval. The app catches up. |
| E6 | Capture fails after accept (rows 8, 9) | Force capture failure (expired or already-voided hold, or a simulated Viva error through a fault switch in the sandbox environment) | After 3 attempts the order is `capture_failed` and a document is created in `alerts`. The customer still sees "Accepted, preparing" (no failure wording, no charge message). Cron retries every 10 minutes. If the fault is removed, a retry moves it to `captured` (row 9) and the alert is still acknowledgeable. No Onslip sale is left looking paid before capture. |
| E12 | Onslip create fails after the hold (row 5) | Force Onslip order creation to fail with a 4xx (fault switch), and once with repeated 5xx for 2 minutes | Order goes `authorized` to `voided` with `closedReason=queue_failed`. Hold voided at Viva. Customer sees "shop could not take your order" and is not charged. No Onslip order exists. Payment state `voided`. |
| E13 | Staff cancel after accept, before capture (row 15) | Accept in Onslip, block capture (or cancel inside the capture window, also from `capture_failed`), then cancel the order in Onslip | Order `voided` with `closedReason=cancelled_by_shop`. Hold voided. Customer sees "the shop cancelled your order, you were not charged". No capture exists. A late capture retry must not fire after the void. |
| E14 | Staff cancel after capture (row 16) | Capture succeeds (order `captured`, repeat once at `ready`), then cancel in Onslip. Run once the same day and once with the captured transaction dated a day earlier (simulate in the contract test if the demo cannot age a transaction) | Order `refunded` with `closedReason=cancelled_by_shop`. Same day: the Viva transaction is voided. Later day: it is refunded. Payment state `refunded` in both. Customer wording says money is being returned. If the void or refund call fails, a staff alert exists and the order is not left looking completed. |
| E7 | Customer closes the checkout tab | Open checkout, close it before paying | Order stays payment_pending, then expires cleanly. No Onslip order is created before the hold exists. Returning to the app offers retry or cancel. |
| E8 | Network loss mid-payment | Turn on airplane mode after tapping pay, then after paying but before the return | App shows an honest "checking" state, never "failed" unless known. On reconnect, it shows the true state. No double order, no double hold when the user retries. |
| E9 | App killed while waiting | Force-stop the app while queued, accept in Onslip, reopen | App opens on the correct current state. A push notification (if enabled) arrived or the state refreshes on launch. |
| E10 | Double tap and two devices | Tap pay twice. Open same account on two devices | One order only. |
| E11 | Staff accepts after the user cancelled (if cancel exists) | Race cancel against accept | Exactly one outcome, consistent in all three places. |

Every scenario ends with a reconciliation check: no orphan hold in Viva demo, no stray order in Onslip sandbox.

## 4. Go/no-go gates (manual, run first)

Record each as pass or fail with evidence (screenshot or pasted response) in `docs/research/`. A fail is escalated to the project lead before any design work continues.

**G1: Viva demo pre-authorization.**
- Steps: get a demo token. Create a Smart Checkout order with the pre-auth flag. Pay with a demo test card. Capture the full amount. Repeat with a new order and void it. Repeat once with a partial capture to learn whether it is allowed.
- Pass: the hold appears, capture settles once, void releases the hold, and the amounts match. Also write down: the exact pre-auth flag name, whether 1796 fires for a pre-auth, how long a hold lasts, and how the page returns to the app.
- Fail: demo cannot pre-authorize through Smart Checkout. Design changes.

**G2: Hidden custom Onslip payment method.**
- Steps: in the sandbox realm create a custom payment method with `hidden: true`. Create a take-out order that stays `requested` and attach a prepayment with `payment-reference` set to a Viva demo transaction id. Accept it as staff on the POS and complete it.
- Pass: the card terminal does not open or prompt. The order carries the payment. The sale is recorded as paid in full, with the right method name and reference on the receipt. The order accepts the payment while still `requested`. Z-report or end-of-day totals include it once.
- Fail: the terminal opens, the payment is rejected on a `requested` order, or the sale is recorded wrongly or twice.

**G3: Onslip webhook states.**
- Steps: create an `orders` trigger with `type=take-out` pointing at a dev Worker URL (or a request inspector). Accept one order, reject another, then mark shipped and fulfilled.
- Pass: a webhook arrives for `active` and for `cancelled`, within a few seconds. The Hawk signature verifies with `@onslip/hawk`. Write down retry behaviour by returning a 500 once and observing redelivery, and whether the body has a stable event id for dedupe.
- Fail: no event for `active` or `cancelled`. Fallback is polling, which Onslip discourages. Escalate.

**G4: Live realm capability (owner check, read-only).**
- Steps: the owner confirms in the live Backoffice that the `take-out-orders` feature can be enabled for the realm, and that the key menu can issue a key with limited permissions. No order, payment method or trigger is created on live at this point.
- Pass: both are available on the live plan. The owner states what the plan cost is, if any, and the permission set the key can have.
- Fail: feature not available or no key. Escalate. Nothing is built for live.

G2 and G3 must also be confirmed again on live at the first controlled live order (checklist step 8), because sandbox and live may differ.

## 5. Accessibility, localisation, quotas

### Accessibility
- Screen reader: TalkBack walk through the whole order flow on a real Android phone. Every control has a label. Focus order follows reading order. Status changes (accepted, ready, rejected) are announced without the user moving focus.
- Text scale up to 200 percent: no clipped text, no hidden buttons, in Swedish (long words) and English.
- Touch targets at least 48 dp. Contrast checked at 4.5:1 for text. State is never shown by colour alone. Add an icon or word.
- Motion: respects the system "remove animations" setting. No timers that expire unexplained. The expiry countdown is readable by a screen reader and not announced every second.
- Checked with the Flutter semantics tests (`meetsGuideline` for labelled tap targets, tap target size, text contrast) plus the manual TalkBack pass.

### Localisation
- Swedish is the default. English is the second language. Every user-visible string comes from ARB files. A test fails if the two files have different keys or if any string is missing a translation or has an unused placeholder.
- A lint rejects hard-coded user text in widgets.
- Check formats: kronor and öre with a comma decimal and the right currency symbol, 24-hour time, Swedish date format, plural forms (1 vara, 2 varor).
- Server messages shown to the user (rejection reasons, capture failures) are codes mapped to translated text in the app, not free text from the Worker.
- A native Swedish speaker reviews the Swedish text once before release.
- Goldens in both locales (section 2.1) catch overflow.

### Quotas (Spark and Workers free)
- Budget on paper first: reads, writes and Worker requests per order, times expected orders per day, with a safety margin of 3 times. Keep it in the repo.
- Count per order in the sandbox E2E: Firestore reads and writes, Worker requests, subrequests. Pass: one order uses fewer than 50 subrequests per invocation and stays within the budget.
- Worker CPU: the free tier allows 10 ms CPU per invocation. Measure the Hawk and Viva signing and JSON work with `wrangler dev` and the dashboard CPU time. Alert if any route goes over 5 ms on average. If this fails, the Worker needs the paid plan or less work per request, and the project lead must hear about it early.
- Status screen: no tight polling. Prefer a Firestore listener, and check read counts, because a listener charges a read per changed document per client. Test with 5 simulated waiting customers and extrapolate.
- Cron: stay within 5 Cron Triggers per account. The reconcile job must finish inside the per-invocation limits even with many pending orders (page the work).
- Spark limits are hard caps that switch the product off until the next day. A weekly look at the usage dashboard during beta, and a warning at 60 percent of any daily limit.
- Do not add a billing account to the Firebase project. It would upgrade to Blaze automatically.
- Firebase Auth: email and Google only. A test confirms no phone sign-in path exists, since SMS is not on Spark.

## 6. Tooling (minimal, all free)

- Flutter: built-in `flutter_test`, `integration_test`, golden files, and `mocktail` for fakes.
- Worker: `vitest` with the Cloudflare Workers pool (Miniflare), and `wrangler dev` for manual sandbox runs. Fixtures are plain JSON files in the repo.
- Firestore rules: Firebase Emulator Suite with `@firebase/rules-unit-testing`.
- Secret scan: `gitleaks`. Config lint: one small Node script run in CI. No extra framework.
- CI: GitHub Actions free tier. Jobs: Worker tests and lint, Flutter analyze and test and goldens, rules tests, secret scan. The Android emulator integration run is manual or nightly, to save minutes.
- Manual sandbox runs: a one-page checklist in the repo (this file's sections 3 and 4) and a results log. No test management tool.
- Do not add: contract-testing brokers, paid device farms, load-testing services. Order volume for one shop does not justify them.

## 7. Order of work

1. G1 to G4 (blocking). The outbound wrapper and its table tests in parallel, since Rule 1 must hold before the first sandbox call.
2. Config lint and secret scan in CI before any secret exists.
3. State machine and idempotency unit tests written before the Worker code (test first).
4. Rules tests with the first Firestore schema.
5. Contract fixtures from the G1 to G3 recordings.
6. Flutter tests alongside each screen. Sandbox E1 to E11 once the flow works.
7. Accessibility and quota pass before beta. Go-live checklist (1.7) last.

## 8. Known risks and gaps

- Sandbox may differ from live (G2 and G3 especially). The controlled first live order is the only real check of that.
- Viva demo behaviour on hold expiry and webhooks is undocumented. Scenarios E3 and E6 may need a fault switch built into the dev Worker to force failures. That switch must itself be absent from production builds, and the config lint should check for it.
- If the Onslip client library cannot use a custom fetch, the guard is weaker than designed. See 1.2.
- Webhook retry and signature behaviour is unconfirmed until G3 is done.
- Real-device checks (TalkBack, large text) are manual and depend on one person's time.

STATUS: DONE
