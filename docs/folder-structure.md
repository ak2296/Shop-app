# Twins App: Folder Structure

Status: planning document, no code exists yet. It builds on the architecture decisions D1 to D10 and on `docs/research/onslip-viva-spike.md`. Field-level data design lives in `docs/database-schema.md`.

## 1. Monorepo at a glance

```
Twins app/
  app/          Flutter Android app (Dart, Material 3)
  worker/       Cloudflare Worker (TypeScript): the only backend
  firebase/     Firestore rules, indexes, emulator config and rules tests
  docs/         Specs, research, this document, the schema
  .github/      Optional, later: CI workflows
  .gitignore    Already exists at the root
```

Each part has its own toolchain and lock file, and none imports code from another. The only contract between the app and the Worker is the HTTP API. The contract between both and the database is `docs/database-schema.md`. A change to the schema must update that file in the same commit.

One assumption to confirm (see risk R1 in section 6): there are two Firebase projects, one for `dev` and one for `prod`, both on Spark. The `firebase/` folder holds a `.firebaserc` with an alias for each.

## 2. The Flutter app

Layout is feature-first. Each feature owns its screens, state and data access. Code shared by several features goes in `core/`. A feature may import `core/` but never another feature's internals. The only exception is that features may read the shared providers in `core/` (current shop, signed-in user).

```
app/
  pubspec.yaml               Dependencies: riverpod, go_router, firebase_*, google_sign_in, a Custom Tabs launcher, app_links, shared_preferences
  analysis_options.yaml      Lint rules
  l10n.yaml                  gen-l10n config: ARB folder, template app_en.arb, generated output folder
  config/
    dev.json                 Non-secret build values for --dart-define-from-file: WORKER_BASE_URL, SHOP_ID, ENV
    prod.json                Same keys for production
  android/
    app/src/dev/             Dev flavor: applicationId suffix, google-services.json (gitignored)
    app/src/prod/            Prod flavor: google-services.json (gitignored)
    app/src/main/AndroidManifest.xml   App Link intent filter for the payment return URL
    key.properties           Release signing config (gitignored)
  lib/
    main.dart                Entry point: Firebase init, ProviderScope, runApp
    app.dart                 MaterialApp.router: theme, locale resolution, router
    core/
      config/                Reads the --dart-define values (env, worker URL, shop id)
      routing/               go_router setup: route table, auth redirect guard, deep link handling for the payment return
      theme/                 Material 3 ColorScheme, text theme, spacing and component themes
      l10n_support/          Locale fallback rule (unsupported locale falls back to en), money and date formatting helpers
      network/               Worker API client: base URL, attaches the Firebase ID token, maps errors to typed failures
      firebase/              Providers for FirebaseAuth, Firestore, Messaging
      shop/                  The single "current shop" provider (fixed in phase 1, picker-ready)
      widgets/               Shared widgets: loading, error, empty states, status chip, price text
      utils/                 Small pure helpers
    features/
      auth/                  Welcome, sign in, register, verify email, Google sign-in, auth state provider
      menu/                  Menu list, product detail, modifiers. Reads menu/current from Firestore
      cart/                  Cart state held on the device only (see schema section 4), cart screen
      checkout/              Review, start payment through the Worker, open Custom Tab, handle App Link return, payment wait screen
      orders/                Order status tracker (live listener), orders list (collection group query), order detail and receipt
      account/               Profile, language, delete account (calls the Worker), sign out
      settings/              Notification permission and preferences, about, legal links
      booking/               PHASE 2: placeholder folder only, not wired into navigation
    l10n/
      app_en.arb             Template and fallback language
      app_sv.arb             Swedish
      generated/             gen-l10n output (committed, so a build never depends on a generation step)
  test/                      Unit and widget tests, mirroring lib/ (test/features/cart/..., test/core/...)
  integration_test/          End-to-end flows against the Firebase emulator and a Worker running in dev
```

Each feature folder uses the same three sub-folders so a new contributor knows where things are:

- `presentation/` holds screens, widgets and Riverpod controllers.
- `domain/` holds plain Dart models and pure logic (cart totals, order status mapping).
- `data/` holds repositories that talk to Firestore or the Worker.

Where the cross-cutting pieces live:

| Concern | Location |
|---|---|
| Strings (sv, en) | `lib/l10n/*.arb`, accessed through `AppLocalizations`. English is first in the supported list so it is the fallback |
| Theme | `lib/core/theme/` |
| Routing | `lib/core/routing/`, with each feature exposing its own route definitions to the central table |
| Order status wording | `features/orders/domain/`: one mapping from server status plus `closedReason` to the customer states in UX spec section 7 |

## 3. The Cloudflare Worker

One Worker, one deployable. The code is split by responsibility so the dangerous parts (outbound calls, state changes) each have exactly one home.

```
worker/
  package.json               Scripts: dev, test, deploy:dev, deploy:prod, typecheck, lint
  tsconfig.json
  wrangler.toml              Committed. Two environments (dev, prod): non-secret vars, KV bindings, cron trigger "* * * * *"
  .dev.vars                  Local secrets for `wrangler dev` (gitignored)
  .dev.vars.example          Committed list of required secret names with fake values
  src/
    index.ts                 Exports fetch (router) and scheduled (cron) handlers
    env.ts                   Typed Env, plus config validation at startup (refuses to run with mixed dev and prod hosts)
    routes/
      router.ts              Path matching and shared error and CORS handling
      orders.ts              POST /orders (create and start payment), GET /orders/:id (refresh from sources)
      account.ts             DELETE /account (anonymise orders, remove user data)
      payment-return.ts      GET /return/:orderRef: redirects to the app link. A UX hint only, never changes order state
      wellknown.ts           Serves /.well-known/assetlinks.json for the Android App Link
      health.ts              GET /health
    middleware/
      auth.ts                Verifies the Firebase ID token (Google public keys cached in KV), checks email_verified before payment routes
    webhooks/
      viva.ts                Viva events 1796, 1797, 1798 and the Viva URL verification handshake
      onslip.ts              Onslip orders trigger: verifies the Hawk header with @onslip/hawk
      inbox.ts               Stores the raw body first, dedupes, returns 200, then hands over to the state machine
    integrations/
      onslip/                client.ts (Hawk-signed calls), menu.ts, orders.ts, take-out-status.ts, mapping.ts (Onslip product to our menu), types.ts
      viva/                  auth.ts (OAuth client credentials, token cached in KV), orders.ts (Smart Checkout with pre-auth), transactions.ts (capture, void, get), types.ts
      fcm/                   push.ts: Firebase Cloud Messaging HTTP v1 sends, removes dead tokens
    firestore/
      client.ts              REST wrapper: get, runQuery, commit (batched writes with preconditions)
      auth.ts                Service account JWT to access token, cached in KV
      codec.ts               Converts plain objects to and from Firestore REST value format
      paths.ts               All collection path builders in one place
      repos/                 One file per collection: orders, payments, events, inbox, menu, shops, users, alerts
    guard/
      fetch.ts               guardedFetch: the only place global fetch is called (Rule 1 guard)
      hosts.ts               Allowlist per environment, and the list of live Onslip and Viva hosts
    orders/
      state-machine.ts       Statuses, allowed transitions table, pure function canTransition
      transition.ts          The one function that applies a transition atomically (order, event, payment in one commit)
      service.ts             Orchestration: create order, handle authorisation, queue to Onslip, capture, void
      pricing.ts             Re-prices a cart against the cached menu. Client prices are never trusted
      references.ts          Validates the order reference (13-digit ms plus UUID)
    cron/
      index.ts               Entry for the minute tick: runs the jobs below with a per-tick work cap
      reconcile.ts           Finds stale orders and reprocesses unfinished inbox items
      expire.ts              Cancels unanswered queued orders, voids holds
      menu-sync.ts           Every 15th minute: reads Onslip, diffs, writes only changes
      cleanup.ts             Deletes old inbox and event documents past retention
    shops/
      config.ts              Loads and caches per-shop config (realm, location, accept window, hidden payment method id)
    util/                    ids, time, errors, structured logger (never logs tokens or card data)
  test/
    unit/                    State machine table, guard, pricing, codec, reference validation
    integration/             Route and webhook flows with fake Firestore, Onslip and Viva servers
    fixtures/                Recorded sample payloads from Onslip test realm and Viva demo (secrets and PII removed)
    helpers/                 Fake fetch, fake KV, fake clock
  vitest.config.ts           Uses the Workers test pool
```

Rules that keep the Worker safe:

1. Global `fetch` is called only inside `src/guard/fetch.ts`. A lint rule (`no-restricted-globals`) enforces it. Every integration module takes the guarded function as a dependency, which also makes tests easy.
2. `src/orders/transition.ts` is the only code allowed to change an order's `status`. A lint rule or a code review check should flag any other write to that field.
3. Webhook handlers never do business work before the raw payload is stored. Storing comes first, then answer 200, then process.

## 4. Firebase folder

```
firebase/
  firebase.json              Points at the rules and indexes files and configures emulators (auth, firestore)
  .firebaserc                Project aliases: dev and prod (project ids are not secret)
  firestore.rules            Security rules (see schema section 8)
  firestore.indexes.json     Composite indexes, plus single-field overrides for collection group queries
  package.json               Dev dependencies for the rules tests only
  test/
    rules.test.ts            Rules unit tests using @firebase/rules-unit-testing against the emulator
```

## 5. Environment and secret files

| Item | Where it lives | Committed? |
|---|---|---|
| Worker secrets in production: Onslip Hawk keys, Viva OAuth client id and secret, Firebase service account JSON | `wrangler secret put <NAME> --env prod` (stored by Cloudflare) | No, never in a file |
| Worker secrets for dev | `worker/.dev.vars` for local runs, `wrangler secret put --env dev` for the deployed dev Worker | `.dev.vars` is gitignored |
| Names of required secrets | `worker/.dev.vars.example` | Yes, with fake values |
| Non-secret Worker settings: environment name, host allowlists, KV ids, cron schedule | `worker/wrangler.toml` | Yes |
| `LIVE_WRITES_ENABLED` | Absent by default. Set only at go-live as a prod var | Not set in any committed file |
| Flutter build values (worker URL, shop id) | `app/config/dev.json`, `app/config/prod.json` | Yes: no secrets |
| Firebase client config | `app/android/app/src/{dev,prod}/google-services.json` | Gitignored. The values are not truly secret, but ignoring them keeps the repo safe to share |
| Android release keystore and `key.properties` | Outside the repo, referenced from `app/android/key.properties` | Gitignored |
| Service account JSON for local scripts | Never stored in the repo or on disk beyond `.dev.vars` | Gitignored |

Entries the root `.gitignore` must cover (verify the existing file includes them): `worker/.dev.vars`, `worker/.wrangler/`, `worker/node_modules/`, `firebase/node_modules/`, `firebase/*-debug.log`, `app/android/key.properties`, `app/android/app/src/*/google-services.json`, `*.jks`, `*.keystore`, `*-service-account*.json`, `.dart_tool/`, `app/build/`.

Secrets are per environment and per shop's Onslip realm. With multi-shop (D8) the Onslip keys are held as one JSON secret, `ONSLIP_KEYS_JSON`, a map from realm to key. Adding a shop in a new realm then means updating one secret.

## 6. Test folders, and risks found while planning

Test locations:

- `app/test/`: unit and widget tests. `app/integration_test/`: flows on a device or emulator.
- `worker/test/`: unit, integration, fixtures, helpers (section 3).
- `firebase/test/`: rules tests.

Worker tests that must exist before any live call: the Rule 1 guard (refuses non-GET to live hosts, refuses unknown hosts, rejects redirects to other hosts), the state machine table, idempotent replays of the same webhook, and pricing from the cached menu.

Risks and suspected problems in D1 to D10. None of these were changed. They are for the project lead to decide.

- **R1, separate Firebase projects (D3, D10).** The decisions do not say whether dev and prod share a Firebase project. If they do, a dev Worker bug writes into production data. Recommend two Spark projects. Cost: nothing.
- **R2, guard as a deny list is not enough (D5).** Refusing writes to "production hosts" only works if the list of production hosts is complete. The spike names the test Onslip host but not the live one. Recommend the guard works as an allowlist per environment (unknown hosts refused), with the live host list as a second layer. It must also refuse redirects that leave the allowlist.
- **R3, prod environment before go-live (D5).** Under the guard, the prod Worker cannot register the Onslip webhook trigger or request a Viva token, because both are non-GET calls to live hosts. That is intended, but it means go-live is a deliberate checklist step: set the flag, register the trigger, store Viva production credentials.
- **R4, Worker CPU limit of 10 ms (D2).** The free plan allows 10 ms of CPU per invocation. RS256 signing for the service account token, Hawk verification, and parsing of large Firestore REST responses all use CPU. Menu sync and the cron tick are the likeliest to break the limit. Mitigations built into this plan: the access token is cached in KV, pricing reads a compact menu copy from KV rather than the Firestore REST document, and menu sync compares a hash before doing any work. Measure early in the dev environment. If it fails, the next step is the paid Workers plan (about 5 USD per month), not a redesign.
- **R5, 50 subrequests per invocation (D2, D8).** Every Firestore, Onslip, Viva or FCM call counts. A minute tick that loops over all shops and all stale orders can exceed 50. The cron code caps work per tick (suggested: 8 orders) and relies on later ticks to continue.
- **R6, App Link needs a verified HTTPS host (D1).** Android App Links need `assetlinks.json` served over HTTPS from the link's domain. The plan serves it from the Worker (`wellknown.ts`). The Viva return URL must point at that domain. Whether Viva Smart Checkout allows a custom return URL is an open question in the spike.
- **R7, Firebase Cloud Messaging needs the same service account (D2, D3).** The Worker sends push messages with the FCM HTTP v1 API, so the service account needs a role that covers Firestore and FCM. Request one access token with the broad `cloud-platform` scope and cache it. Keep this account's JSON only in Worker secrets.

Further risks about the state machine and data are in `docs/database-schema.md` section 11.
