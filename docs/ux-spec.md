# Twins App: UX Specification

Version 0.1 (draft for review). Audience: the developer and the shop owner.
Platform: Android first (Flutter, Material 3). iOS later. No code in this document.

> **Decisions (2026-12-14). These take precedence over the text below.** See `architecture-decision.md`.
> - **Phone (SMS) sign-in is removed.** The Firebase Spark plan does not offer it. The only login methods are Google sign-in and email with password (email must be verified before paying). Ignore every mention of phone sign-in, the code-entry screen, SMS autofill and SMS quota below.
> - **Shop answer window:** 10 minutes by default. Each shop can change it in its settings.
> - **Language:** the app always starts in **Swedish**, whatever the device language. The user can switch to English in Settings, and the choice is remembered. Ignore any rule below that follows the device language.
> - **Pay button:** "Betala och beställ" / "Pay and place order" (the owner approved this on 2026-12-14).
> - **New-order chime:** the Onslip POS plays a chime when a `requested` take-out order arrives. This is Onslip's built-in behaviour, so nothing needs to be built in the app. It is confirmed during gate G3 on the test POS.
> - **Ready for pickup:** kept. Staff mark the order as ready in the POS.
> - **Table booking (phase 2):** no charge for now.

## 1. What this app is

Twins App lets a customer of one café order from their phone, pay, and pick the order up at the shop. The shop keeps using its existing Onslip POS. The app has no staff or admin screens. Staff see incoming app orders as waiting orders in the POS and accept or reject them there.

The one idea the whole design rests on: **when the customer pays, the money is only held on their card. It is not charged until the shop accepts the order.** If the shop rejects or does not answer in time, the hold is released and the customer pays nothing. Every screen that touches payment or order status must make this clear and must feel trustworthy.

### Scope

- Phase 1: login, menu, cart, pay with hold, live order status, push notifications, order history, reorder, settings, account deletion.
- Phase 2: table booking, possibly with an advance charge or no-show fee. Sketched only (section 8).
- Out of scope: staff or admin UI, loyalty, delivery, tips, vouchers. Not designed here.

### Basic visual direction

Material 3, light and dark themes following the system setting. One accent color taken from the shop's brand once the owner supplies it (open question). Use Material 3 components and tokens as they are; no custom component library in phase 1. Status colors must never carry meaning alone: every status also has an icon and a text label.

## 2. Principles

1. **Say what happens to the money, every time.** Whenever an amount is shown at the payment step or in a waiting state, the screen also says whether it is held, charged or released.
2. **Calm while waiting.** The customer may wait several minutes while staff serve people in the shop. The waiting screen should reassure, not alarm. No spinners with no explanation.
3. **Never leave the customer guessing.** Each state has a plain sentence saying what is happening and what happens next.
4. **Short paths.** Reorder in two taps. Remember the last choices.
5. **Works for everyone.** Accessibility is part of every screen, not a later pass (section 12).

## 3. Shop context (so a shop picker can be added later)

The app always works inside one "current shop". In phase 1 the current shop is fixed to the single café and the customer never chooses.

Rules that keep a picker easy to add later:

- Every shop-dependent screen (Menu, Cart, Checkout, Order status, Orders list, Booking) gets its shop from one shared "current shop" value, never from hard-coded text.
- The shop name appears in the top bar of Menu and in the order summary. In phase 1 it is plain text. Later it becomes a tappable control that opens a shop picker.
- Orders and bookings are stored with a shop identifier. Order history in a multi-shop world shows the shop name on each order.
- The cart belongs to one shop. Later, switching shop with a non-empty cart asks for confirmation and clears the cart.
- Opening hours, paused state, languages of menu text and currency come from the shop record, not the app.
- Notification payloads and deep links carry the shop identifier.
- Navigation: a shop picker would be a new screen reached from the Menu top bar and shown on first launch if more than one shop exists. Nothing else in the navigation changes.

## 4. Screen inventory

### 4.1 Onboarding and login

**Splash.** Logo only, shown while the app checks the signed-in state and the shop status. Never longer than a second or two. If it takes longer, show a progress indicator below the logo.

**Welcome (first launch only).** Purpose: explain the app in one screen and get to login. Elements: logo, one-sentence promise ("Order ahead and pick up at the shop"), a short three-line explanation including the payment hold, "Continue" button, language shown follows the device. A small "Language" link opens the language choice, so a person who wants English on a Swedish phone can switch before login.

**Login.** Purpose: sign in or create an account. Elements: "Continue with Google" button, email and password fields with "Sign in" and "Create account" tabs, "Continue with phone number" option (phase 1 if quota allows, see section 5), "Forgot password" link, a short line explaining why login is required ("So the shop can reach you about your order"), links to Terms and Privacy Policy.

**Create account.** Email, password (show/hide toggle, rules shown before typing), display name (used on the order so staff can call it out), checkbox to accept terms (required, not pre-ticked). After creation, email verification is requested (section 5).

**Verify email.** Explains that a link was sent, button "Resend email" (with a cooldown shown as text), button "I have verified", link to change the email address. Ordering is blocked until verified; browsing the menu is not.

**Phone sign-in.** Phone number field with +46 prefilled, then a 6-digit code screen with auto-fill support, "Resend code" with countdown, and a clear message if the quota is exhausted (section 5).

**Reset password.** Email field, confirmation message that does not reveal whether the address has an account.

### 4.2 Main areas

**Menu (home).** Purpose: browse and add items. Elements:
- Top bar: shop name, shop status chip (Open, Closed, Orders paused), account shortcut.
- Status banner under the top bar when closed or paused (section 10).
- Category tabs or a horizontally scrolling chip row (from POS product groups), sticky while scrolling.
- Product list: name, short description, price in SEK, thumbnail if the POS has one, "Sold out" label when unavailable. A product with required options shows a chevron instead of a quick-add button.
- Search field (phase 1 only if the menu is long; open question).
- Floating cart bar at the bottom, visible when the cart has items: item count, total, "View cart". Sits above the bottom navigation.

**Product detail (bottom sheet, full screen when text is large).** Purpose: choose options and quantity. Elements: name, description, allergens if the POS provides them (open question), option groups from the POS (required groups marked "Required", single choice as radio, multiple choice as checkboxes, price add-ons shown as "+ 10,00 kr"), free-text note field (limited length, shown only if the shop wants notes; open question), quantity stepper, "Add to cart, 58,00 kr" button that updates live. The button is disabled with an explanation until required options are chosen.

**Cart.** Purpose: review and edit. Elements: list of lines with options, quantity steppers, swipe-to-remove with an always-visible "Remove" alternative, note to the shop (optional), pickup time choice (see below), total including VAT line, "Go to payment" button. Shows items that have become unavailable since being added, with a message and a "Remove" action, and blocks payment until resolved.

Pickup time: phase 1 offers "As soon as possible" only. Scheduled pickup time is an open question, since the POS waiting-order model may not support it.

**Checkout.** Purpose: confirm and pay. Elements: order summary, total, name on the order, payment method (card via Viva; see open questions for saved cards and Swish), the **hold explanation panel** (section 9), and the main button "Pay and place order" (Swedish: "Betala och beställ"). The button label says "send to shop", not just "pay", so nobody thinks the order is already confirmed. Below the button, one line: "Nothing is charged until the shop accepts."

**Payment (Viva hosted or embedded step).** The card entry and any bank authentication (3-D Secure) happen here. The app shows a header "Secure payment", the amount marked "to be held", and a Cancel link. The app must handle the customer returning from the bank app and the Android back button gracefully (section 11).

**Order status.** The most important screen after Checkout. Purpose: show where the order is and what happens to the money. Elements:
- A large status headline and icon (one of the states in section 7).
- A progress tracker with the steps: Sent, Accepted, Ready, Collected. The rejected, expired and failed outcomes replace the tracker with a clear outcome panel.
- A money line that always states the payment position: "Held, not charged", "Charged", "Released, you were not charged".
- Order number (short, readable aloud at the counter) and a pickup code if the shop wants one (open question).
- Order contents and total.
- Shop contact (call button, address) for questions.
- Contextual actions: "Cancel order" while waiting (see open question on whether the customer may cancel), "Order again" on end states, "Get help".
- The screen updates live without pull-to-refresh. A subtle "Updated just now" timestamp helps people trust it.

**Orders (history).** Purpose: past and active orders. Elements: active order pinned at the top as a card with live status, then a list newest first with date, order number, item summary, total and a status chip. Each row has "Order again". Tap opens Order status in read-only form. Empty state in section 11.

**Account.** Purpose: manage profile and reach settings. Elements: name, email or phone, sign-in method, "Edit profile", "Settings", "Help and contact the shop", "Terms", "Privacy policy", "Sign out", "Delete account" (visually separate, lower on the page, not red-alarming but clearly labelled).

**Settings.** Purpose: preferences. Elements: Language (System default, Svenska, English), Notifications (opens a screen with a switch per type where the platform allows, plus a link to Android system settings and a warning if system notifications are off), Theme (System, Light, Dark; optional in phase 1), About (version, licenses).

**Delete account.** Explains what is removed and what is kept (see section 5), asks for re-authentication, requires typing or confirming, final button "Delete my account". Blocked with an explanation if the customer has an active order or hold.

### 4.3 Phase 2 screens (sketch only)

**Book a table**, **Booking confirmation and status**, **My bookings**. See section 8.

## 5. Login, account and deletion

### Why login is required

The shop wants to trace fake orders and bookings. The app explains this plainly on the login screen as a benefit to the customer ("so the shop can reach you about your order"), not as suspicion.

### Methods (Firebase Authentication)

- **Email and password**: free, no quota. Require email verification before the first order. This gives the shop a traceable contact.
- **Google sign-in**: free, fast on Android, email already verified by Google. Recommended as the primary button.
- **Phone number with SMS code**: removed. It is not available on the Firebase Spark plan. Reconsider only if the project moves to a paid plan.
- **Sign in with Apple**: not needed on Android. Apple requires it on iOS if other social logins are offered, so plan for it when iOS is built.
- Anonymous or guest ordering is deliberately not offered, because it defeats the purpose of login.

### Session behavior

Stay signed in. Browsing the menu while signed out is allowed only if the shop wants it (open question); the simplest and recommended rule is that login is required to open the app's main area, as the brief states "login required". Payment requires a verified email or phone.

### Account deletion (Google Play requirement)

- In the app: Account, Delete account.
- Also required: a public web page with the same deletion instructions, whose link goes in the Play Console data safety form (open question: who hosts it).
- The customer must re-authenticate before deletion.
- Deletion is blocked while an order is in the Paying, Waiting, Accepted or Ready state, with the message "You have an order in progress. You can delete your account once it is completed."
- What gets removed: profile, sign-in credentials, saved preferences, notification tokens. What may be kept: order and payment records the shop must keep by accounting law, with personal details removed or detached where allowed. The shop owner must confirm the retention rule (open question). The deletion screen must say this in plain words.
- After deletion: confirmation screen, return to Welcome.

## 6. Navigation map

Bottom navigation with three destinations in phase 1, four in phase 2:

1. **Menu** (home)
2. **Orders**
3. **Book** (phase 2 only)
4. **Account**

```
Splash
 ├─ not signed in -> Welcome (first launch) -> Login
 │                     ├─ Create account -> Verify email
 │                     ├─ Phone sign-in -> Code entry
 │                     └─ Reset password
 └─ signed in -> Main shell (bottom navigation)
     ├─ Menu
     │    ├─ Product detail (sheet)
     │    └─ Cart -> Checkout -> Payment -> Order status
     ├─ Orders
     │    ├─ Order status (active or past)
     │    └─ Order again -> Cart
     ├─ Book (phase 2)
     │    └─ Book a table -> Booking confirmation
     └─ Account
          ├─ Edit profile
          ├─ Settings -> Language, Notifications, Theme
          ├─ Help and contact
          └─ Delete account
```

Rules:

- The Cart opens from the floating cart bar, not a separate tab.
- After payment succeeds, Order status replaces Checkout in the back stack. Back from Order status goes to Menu, not back into payment.
- A tapped push notification opens Order status for that order directly, even from a cold start, and Back from there goes to Orders.
- An active order is also surfaced as a small persistent banner above the bottom navigation on Menu ("Your order #214: waiting for the shop"), tap opens Order status.
- Android back button always works predictably; sheets close before screens.

## 7. Order states

Each state has a headline, a money line, a next-step line, an icon and a status chip. Colors are supportive only.

| State (customer wording) | Meaning | Money | Customer sees |
|---|---|---|---|
| Paying | Customer is in the payment step | Not held yet | "Completing payment" |
| Waiting for shop | Hold placed, order is waiting in the POS | Held, not charged | "Sent to the shop. Waiting for them to accept." |
| Accepted, preparing | Staff accepted, payment captured, sale registered | Charged | "The shop accepted your order and is preparing it." |
| Ready for pickup | Staff marked it ready | Charged | "Your order is ready. Show order number 214." |
| Completed | Collected | Charged | "Completed. Thank you." with receipt access |
| Rejected | Staff rejected | Released, not charged | "The shop could not take your order. You have not been charged." |
| Expired | No answer in time | Released, not charged | "The shop did not answer in time. You have not been charged." |
| Payment failed | Bank declined, authentication failed or timeout | Not held | "Your payment did not go through. Nothing was charged." |
| Shop could not take order (`closedReason=queue_failed`) | Hold placed but the order could not reach the POS | Released, not charged | "The shop could not take your order right now. You have not been charged." (Same screen as Rejected.) |
| Cancelled by shop, before charge (`cancelled_by_shop`, order `voided`) | Staff cancelled after accepting, before capture | Released, not charged | SV: "Butiken avbröt din beställning. Du har inte debiterats." EN: "The shop cancelled your order. You have not been charged." |
| Cancelled by shop, after charge (`refunded`) | Staff cancelled after the payment was captured | Being returned | SV: "Butiken avbröt din beställning. Pengarna betalas tillbaka och syns på ditt konto inom några bankdagar." EN: "The shop cancelled your order. Your money is being returned and will show on your account within a few banking days." |
| (server `capture_failed`) | Capture failed after accept. Staff are handling it | Held | Show **Accepted, preparing** unchanged. The customer is not shown a technical failure. Staff resolve it at the counter. |

Notes:

- "Accepted" and "Preparing" are merged into one customer state unless the POS gives a distinct signal.
- Whether the POS can signal "Ready" and "Completed" is an open question. If not, Ready is dropped and Completed becomes automatic some time after Accepted, and the design changes the tracker to Sent, Accepted, Collected.
- A cancelled-by-customer state is only added if customer cancellation is allowed (open question).
- Terminal states stay in history. Rejected, Expired and Failed offer "Order again".

## 8. Table booking (phase 2, sketch only)

Nothing here is final. It exists so phase 1 leaves room for it (a Book tab slot, shop-scoped data, payment hold reused).

**Flow sketch:**
1. Book tab: choose date, time, number of guests. Only slots the shop offers are selectable. Unavailable dates are shown disabled with a reason.
2. Optional note (allergies, high chair).
3. Review: summary plus the shop's booking policy in plain words, for example "Free cancellation until 24 hours before. After that, a no-show fee of 100 kr may be charged."
4. If the shop requires a deposit or no-show guarantee: payment step using the same hold mechanism. The key wording difference: for a no-show fee the money is **held or the card is saved, and charged only if you do not show up**. The copy must be reviewed by the shop owner and checked against Swedish consumer rules before launch.
5. Booking states: Requested (waiting for the shop to confirm), Confirmed, Declined, Cancelled by you, Cancelled by shop, Completed, No-show. Same pattern as orders: headline, money line, next step.
6. My bookings: upcoming and past, with "Cancel" and "Change" where the policy allows, and a visible countdown to the free-cancellation deadline.
7. Notifications: confirmation, reminder (for example two hours before), changes from the shop.

**Open for phase 2:** how bookings reach the shop (Onslip has no known table booking feature we can rely on), whether deposits are held or charged, no-show fee amounts and legal wording, walk-in and capacity rules.

## 9. Main flows, step by step

### 9.1 First launch

1. App opens on Splash. It checks signed-in state and fetches shop status.
2. Not signed in: Welcome screen in the device language (Swedish if the device is Swedish, English for any other language, since only these two are supported).
3. Customer taps Continue and arrives at Login.
4. After login (flow 9.2), the app asks for notification permission **with a short explanation first**: "We will tell you when the shop accepts your order." On Android 13 and later this is a system prompt; show our explanation screen before triggering it, and only at this point of clear value, not on app start. If the customer declines, continue normally and rely on in-app live status (see section 11, notifications off).
5. Menu opens.

### 9.2 Login

1. Customer chooses Google, email or phone.
2. Google: system account picker, then straight to Menu (first time, also asks for display name if Google provides none).
3. Email, new account: enters name, email, password, accepts terms, taps Create account. App sends a verification email and shows Verify email. Customer can browse the menu while waiting.
4. Email, returning: enters email and password, signs in.
5. Phone: enters number, receives code, enters it. If code is wrong, inline error and attempts remaining are not exposed; after repeated failures show a wait message.
6. Errors are inline, specific and kind (section 11). Never clear typed fields on error.
7. Success leads to Menu. Ordering is allowed once the email or phone is verified.

### 9.3 Order and pay

1. Menu. Customer browses categories and taps a product.
2. Product without required options: a plus button adds it directly with haptic feedback and the cart bar updates. Product with options: detail sheet opens, customer picks options, taps "Add to cart".
3. Cart bar shows count and total. Customer taps View cart.
4. Cart: edits quantities, adds optional note, checks the total. Taps Go to payment.
5. Before moving on, the app rechecks with the shop that all items are still available and the shop is open and accepting orders. If not, the customer stays in Cart with a specific message.
6. Checkout: reviews the summary and the hold explanation panel, taps "Pay and place order".
7. Payment: enters card details (or uses saved card or Google Pay if enabled), completes bank authentication if asked.
8. Payment succeeds as a hold. The app creates the order in the POS as a waiting order.
9. Order status opens showing **Waiting for shop**, with the money line "Held, not charged".

**Hold explanation panel (Checkout).** Short, always visible, not hidden behind an info icon:
- Heading: "How payment works"
- Three lines with icons: "1. We hold the amount on your card. 2. The shop accepts your order, and only then is the money charged. 3. If the shop cannot take it, the hold is released and you pay nothing."
- A "More about holds" link opens a short sheet explaining that a hold can show as a reserved amount in the bank app and may take a few days to disappear from the bank's view after release, depending on the bank.

### 9.4 Waiting, accept, reject

**Waiting for shop.**
1. Order status shows a calm animation (static if reduced motion is on), the headline "Waiting for the shop to accept", and the money line "Held, not charged".
2. A timer helps set expectations: "The shop usually answers within a few minutes" (only shown if true; do not promise times the shop cannot keep) and a plain deadline: "If the shop has not answered by 14:32, the hold is released automatically."
3. The customer may leave the app. A push notification arrives at each change. The persistent banner on Menu shows the live state.
4. The "Get help" action offers a call to the shop.

**Accepted.**
1. Push: "Your order was accepted. Your payment has been charged." (Swedish in section 13.)
2. Order status updates live to Accepted, preparing, money line "Charged".
3. When the shop marks it ready: push "Your order is ready for pickup", state Ready. A phone vibration and sound follow normal notification settings.
4. Customer collects. State becomes Completed. Receipt available.

**Rejected.**
1. Push: "The shop could not take your order. You have not been charged."
2. Order status shows the Rejected panel: what happened, that the hold has been released, that the amount may take a few days to disappear from the bank's view depending on the bank, an optional shop-provided reason if the POS supplies one, and the buttons "Order again" and "Call the shop".

**Expired (no answer).**
1. After the timeout, the system releases the hold and sets the order to Expired.
2. Push and panel say the shop did not answer in time and the customer was not charged. The tone is neutral, not blaming the shop or the customer.

**If the app is closed during any of this**, tapping the push notification opens the right Order status; opening the app later shows the current state with the persistent banner.

### 9.5 Phase 2: booking

See section 8.

### 9.6 Settings

1. Account, then Settings.
2. Language: tap shows three options, System default, Svenska, English, with the current one marked. Changing applies immediately without restart. System default follows the device (Swedish device means Swedish; anything else means English).
3. Notifications: switches for Order updates (default on and recommended, wording explains that turning it off means the customer must keep the app open), Offers (phase 1: not present, since no marketing is planned). If system notifications are disabled, a banner at the top says so with a button to open Android settings.
4. Theme, About.
5. Settings changes are saved instantly with no Save button.

## 10. Shop closed, paused, sold out, offline

### Shop states

- **Open**: normal.
- **Closed (outside opening hours)**: Menu still browsable. A banner under the top bar: "The shop is closed. Opens tomorrow 07:30." Add-to-cart is allowed only if the shop wants pre-orders (open question); recommended default is disabled add buttons and a Cart that cannot proceed. Reason always stated.
- **Orders paused (shop is busy or manually paused)**: Menu browsable, banner "The shop is not taking app orders right now. Try again in a little while." Payment button disabled. The shop must be able to pause from somewhere without new tools (open question: this probably means a POS setting or flag the app reads). If the pause begins while the customer is in Checkout, Pay is disabled and a clear message appears before any payment starts. If it begins after payment but before acceptance, the order is handled normally.
- **Item sold out**: item stays visible, greyed with a "Sold out" label (text, not only colour), not addable. If it sells out while in a cart, the cart flags the line and blocks payment until removed. Never silently remove an item.
- **Option sold out**: the option is disabled with "Sold out" inside the detail sheet.

### Network states

- **Offline while browsing**: show the last loaded menu (cached) with a banner "You are offline. Prices and availability may be out of date." Add-to-cart is allowed, but Pay is disabled with a message "Connect to the internet to pay".
- **Offline at launch with no cache**: full-screen message "No connection", retry button, and the app does not hang.
- **Connection lost during payment**: the most sensitive case. Never show "Payment failed" if the result is unknown. Show "Checking your payment..." and ask the server for the real outcome; see section 11 error states.
- **Connection lost while waiting for the shop**: the order status stays on screen with a "Reconnecting..." note; the push notification still delivers the outcome; on reconnect the live status refreshes and shows "Updated just now".
- **Slow connection**: skeleton placeholders on lists, not blank screens; a visible progress state after 3 seconds.

## 11. Empty, error and loading states

### Loading

- Menu: skeleton rows for categories and products. If the menu fetch takes over 5 seconds, add a text "Still loading the menu...".
- Buttons that start an action show an inline progress indicator and become disabled to prevent double taps, while keeping the label so TalkBack still announces what it is.
- Payment and order creation use a blocking full-screen "Please wait, do not close the app" only for the short moment it is truly needed; closing is still safe because the server finishes the work.

### Empty

- **Cart empty**: illustration, "Your cart is empty", button "See the menu".
- **Orders empty**: "No orders yet. When you order, it will show up here." with button "See the menu".
- **Category empty or whole menu empty**: "Nothing available here right now."
- **Search no results**: "No matches for 'x'" with a clear-search action.
- **Booking list empty (phase 2)**: "You have no bookings."

### Errors (general)

Error messages say what happened, whether the customer's money is affected, and what to do. They never show codes first; a code may appear small at the bottom for support.

- **Menu failed to load**: "We could not load the menu." Retry button. Cached menu shown if one exists.
- **Generic failure**: "Something went wrong. Please try again."
- **Login errors**: wrong password ("The email or password is not correct"), email in use ("There is already an account with this email. Sign in instead."), weak password (rules shown), unverified email, too many attempts ("Too many attempts. Try again in a few minutes."), Google sign-in cancelled (silent return, no error).

### Errors by payment outcome

For every outcome, the screen states the money position first.

1. **Card declined or insufficient funds**: "Your card was declined. Nothing has been charged." Actions: "Try another card", "Back to cart". The cart is kept.
2. **Authentication (3-D Secure) failed or cancelled**: "The bank could not confirm it is you. Nothing has been charged." Action: "Try again".
3. **Customer cancels in the payment step**: return to Checkout with no error tone: "Payment cancelled. Nothing has been charged."
4. **Payment timed out**: "The payment took too long and was stopped. Nothing has been charged." Action: "Try again".
5. **Unknown result (connection lost or app killed during payment)**: "Checking your payment..." Then the server resolves it to either Waiting for shop (hold exists) or Payment failed. Never let the customer pay twice by accident: when they return, the app finds any pending payment and resumes its status instead of starting a new one. If it cannot be resolved quickly, show "We are still checking. We will tell you as soon as we know. You will not be charged twice." and send a push when known.
6. **Hold placed but the order could not reach the shop**: this is a system fault. The app tells the customer "We could not send your order to the shop. Your hold is being released and you will not be charged." The backend must release the hold automatically; this state is shown as Payment failed with this specific message and a Call the shop action. (The developer should treat this as a must-handle case.)
7. **Shop rejected or timed out**: covered by Rejected and Expired in section 9.4.
8. **Capture failed after acceptance** (hold expired or capture rejected by the bank): "The shop accepted your order but we could not complete the payment. Please contact the shop." with a call button. This is rare; the shop owner must decide how it is handled (open question). The customer must not be told they have been charged unless they have.

### Notification edge cases

- **Notifications off**: Order status shows a gentle note "Notifications are off. Keep this screen open or check back here for updates." with a button to enable.
- **Push delayed or missed**: in-app live status is the source of truth. On app open or return to foreground, status is refreshed first.

## 12. Notifications

Delivered by Firebase Cloud Messaging for these state changes only: payment held and order sent (optional, can be skipped since the user is looking at the screen), accepted, ready, rejected, expired, payment failed (if the customer left the app), and in phase 2, booking events.

- Use a dedicated Android notification channel "Order updates" with high importance for accepted, ready, rejected and expired.
- Keep messages short and self-contained. Include the money outcome in the text, because a customer who only reads the notification must still know whether they were charged.
- No marketing notifications in phase 1.
- Tapping opens the matching Order status.
- Request permission at the right moment (flow 9.1, step 4).
- Notification text follows the app language setting, which means the language preference is stored with the account so the server sends the correct language.

## 13. Copy guidelines and key strings

### Voice

Friendly, calm, direct. Plain words, short sentences, active voice. Say "you", not "the customer". Explain money in every payment message. Avoid financial jargon in the main text: say "held" or "reserved" for hold, not "pre-authorization" or "authorization". Avoid blame. No exclamation marks except where the news is good and short. No jokes in error states.

Swedish: use "du", not "ni". Keep formal tone friendly. Use "butiken" for the shop, "beställning" for order, "reserverat" or "hålls" for the held amount. Verify Swedish wording with the shop owner.

### Terminology (use consistently)

| English | Swedish |
|---|---|
| Order | Beställning |
| Shop | Butiken (or the shop's name) |
| Held (money) | Reserverat |
| Charged | Debiterat |
| Released | Frigjort |
| Pickup | Avhämtning |
| Cart | Varukorg |
| Account | Konto |

Note on "reserverat": Swedish banks and card apps show a held amount as "reserverat belopp". Using the same word the customer sees in their bank app builds trust.

### Money and number formatting

- Currency is always SEK, shown as "58,00 kr" in Swedish and "SEK 58.00" or "58.00 kr" in English (open question for the owner: choose one English style; recommended is to keep "58,00 kr" in both languages because the shop is in Sweden and the receipt is in SEK).
- Swedish formatting regardless of language: decimal comma, space as thousands separator ("1 250,00 kr"), non-breaking space before "kr". Always show two decimals for totals; whole kronor may drop decimals in the menu list only if the whole menu does (decide once).
- Use the device locale formatting library, not hand-built strings.
- Dates and times: 24-hour clock ("14:32"), Swedish date format for Swedish ("14 dec."), English readable date for English.
- VAT: show the total including VAT; a VAT breakdown appears on the receipt.

### Key strings: payment hold and order states

| Where | English | Swedish |
|---|---|---|
| Checkout heading | How payment works | Så fungerar betalningen |
| Checkout line 1 | We reserve the amount on your card. | Vi reserverar beloppet på ditt kort. |
| Checkout line 2 | When the shop accepts your order, the money is charged. | När butiken godkänner din beställning dras pengarna. |
| Checkout line 3 | If the shop cannot take your order, the reservation is released and you pay nothing. | Om butiken inte kan ta emot din beställning släpps reservationen och du betalar ingenting. |
| Checkout under button | Nothing is charged until the shop accepts. | Inget dras förrän butiken har godkänt. |
| Pay button | Pay and place order | Betala och beställ |
| Payment screen amount | {amount} will be reserved, not charged | {amount} reserveras, dras inte |
| Waiting headline | Waiting for the shop to accept | Väntar på att butiken ska godkänna |
| Waiting money line | {amount} is reserved on your card. You have not been charged. | {amount} är reserverat på ditt kort. Du har inte debiterats. |
| Waiting deadline | If the shop has not answered by {time}, the reservation is released automatically. | Om butiken inte har svarat senast {time} släpps reservationen automatiskt. |
| Accepted headline | The shop accepted your order | Butiken har godkänt din beställning |
| Accepted money line | {amount} has now been charged. | {amount} har nu dragits. |
| Ready headline | Your order is ready | Din beställning är klar |
| Ready body | Show order number {number} at the counter. | Visa beställningsnummer {number} i kassan. |
| Completed | Completed. Thank you. | Klar. Tack. |
| Rejected headline | The shop could not take your order | Butiken kunde inte ta emot din beställning |
| Rejected money line | You have not been charged. The reservation has been released. | Du har inte debiterats. Reservationen har släppts. |
| Rejected extra | Your bank may take a few days to remove the reserved amount from view. | Det kan ta några dagar innan banken tar bort det reserverade beloppet. |
| Expired headline | The shop did not answer in time | Butiken hann inte svara |
| Expired money line | You have not been charged. The reservation has been released. | Du har inte debiterats. Reservationen har släppts. |
| Payment failed headline | Your payment did not go through | Din betalning gick inte igenom |
| Payment failed money line | Nothing has been charged. | Inget har dragits. |
| Checking payment | Checking your payment... | Kontrollerar din betalning... |
| Checking payment (long) | We are still checking. You will not be charged twice. | Vi kontrollerar fortfarande. Du debiteras inte två gånger. |
| System fault after hold | We could not send your order to the shop. Your reservation is being released and you will not be charged. | Vi kunde inte skicka din beställning till butiken. Din reservation släpps och du debiteras inte. |
| Push: accepted | Order accepted. {amount} has been charged. | Beställningen är godkänd. {amount} har dragits. |
| Push: ready | Your order is ready for pickup. | Din beställning är klar för avhämtning. |
| Push: rejected | The shop could not take your order. You have not been charged. | Butiken kunde inte ta emot din beställning. Du har inte debiterats. |
| Push: expired | The shop did not answer in time. You have not been charged. | Butiken hann inte svara. Du har inte debiterats. |
| Push: payment failed | Your payment did not go through. Nothing was charged. | Din betalning gick inte igenom. Inget har dragits. |
| Closed banner | The shop is closed. Opens {time}. | Butiken är stängd. Öppnar {time}. |
| Paused banner | The shop is not taking app orders right now. Try again soon. | Butiken tar inte emot appbeställningar just nu. Försök igen snart. |
| Sold out | Sold out | Slutsåld |
| Offline banner | You are offline. Prices and availability may be out of date. | Du är offline. Priser och tillgänglighet kan vara inaktuella. |
| Delete blocked | You have an order in progress. You can delete your account once it is completed. | Du har en beställning på gång. Du kan radera ditt konto när den är klar. |

The copy above is a starting point. The shop owner or a native Swedish speaker should review the Swedish text, and the owner must confirm the timing statements.

### Rules for writing new strings

- Every string exists in both languages before a screen ships. No hard-coded text in the screens.
- Strings with amounts and times use placeholders, never concatenation, because Swedish word order differs.
- Keep strings short enough to survive 200 percent text size and Swedish compound words; allow wrapping, never truncate a money or status line.
- Plural forms handled by the localization system.

## 14. Language

- Supported: Swedish (sv) and English (en).
- Default: the device language if it is Swedish or English. Any other device language falls back to English (open question: or Swedish since the shop is in Sweden; recommendation is Swedish for any non-English device language, because the customer base is local, and the owner should confirm).
- Selector: Settings, Language, with System default, Svenska, English. Also reachable from Welcome before login.
- A change applies at once and is stored with the account so notifications arrive in the same language.
- Product names and descriptions come from the POS. If the POS has only one language, menu text stays in that language in both app languages; the app labels around it are translated. Whether the POS holds both languages is an open question.

## 15. Accessibility (WCAG 2.2 AA equivalents for Android)

- **Touch targets**: minimum 48 by 48 dp for every interactive element, including steppers, chips, close buttons and list actions. Spacing of at least 8 dp between adjacent targets.
- **Text size**: all text scales with the system font size and the app is checked at 200 percent. Layouts must reflow, not clip. Fixed-height rows are not allowed for text content. Bottom sheets become full screen when needed.
- **Contrast**: text at least 4.5 to 1 against its background (3 to 1 for large text), icons and component boundaries at least 3 to 1, in both light and dark themes. Check the shop's accent color against these before adoption.
- **Color is never the only signal**: statuses use icon plus text; errors use icon plus text; sold out uses a label.
- **TalkBack**: every control has a meaningful label; decorative images are hidden from TalkBack. Product rows read as one sentence ("Cappuccino, 45 kronor, add to cart" or "Cappuccino, sold out"). Stepper announces new quantity. Order status headline is a heading and live status changes are announced as polite live regions, so a screen-reader user hears "The shop accepted your order. 58 kronor has been charged" without searching for it. The hold explanation is read in order. Prices are read as "58 kronor", not "58 comma 00 k r".
- **Focus and order**: logical reading order, visible focus indicator for keyboard and switch access, no focus traps in sheets, focus returns to the triggering element after a sheet closes. After errors, focus moves to the first error message.
- **Forms**: persistent visible labels (not placeholder-only), error text tied to the field, correct keyboard types (email, phone, number), autofill hints for email, password and SMS code, show/hide password toggle with a label.
- **Motion**: respect the system "remove animations" setting. With reduced motion, the waiting animation becomes a static icon and transitions become fades or are removed. No flashing content.
- **Timing**: no action requires speed. The deadline for the shop's answer is shown in text. No auto-dismissing messages that carry important information; snackbars with actions stay long enough or become banners.
- **Gestures**: swipe-to-remove always has a visible button alternative. No gesture needs multi-finger or path-based input.
- **Authentication**: no cognitive tests; paste into password fields allowed; password managers supported; SMS code autofill.
- **Orientation**: portrait is primary; the app must not break in landscape and must not lock out users who need landscape.
- **Help**: shop contact (call) reachable from Order status in the same place on every state.
- **Testing**: manual test pass with TalkBack on, font scale 200 percent, display size large, dark mode, and the Accessibility Scanner before every release.

## 16. Open questions

For the shop owner:

1. How long should the shop have to answer? Default: 10 minutes, configurable per shop. The owner should confirm it. Longer waits feel worse; shorter risks rejections from busy staff. What does the owner choose?
2. Can customers cancel an order while it is waiting? Recommended: yes while waiting (hold released), no after acceptance.
3. Should the app allow ordering when the shop is closed (pre-orders), or only when open?
4. How does the shop pause app orders during a rush? It needs a simple switch that the app can read, and the owner should decide who flips it.
5. What happens if the shop accepts but the capture then fails? Who contacts the customer?
6. Are scheduled pickup times wanted, or only "as soon as possible"?
7. Do staff mark orders as Ready in the POS? If not, drop the Ready state.
8. Is a pickup code or only an order number needed at the counter?
9. Text for Swedish copy: review and approve section 13. Which English currency style: "58,00 kr" or "SEK 58.00"?
10. Brand color, logo, photography. Are there product photos in the POS?
11. How long may order and payment records be kept after account deletion, and who hosts the public web page describing deletion?
12. Phase 2: booking rules, deposit or no-show fee amounts, cancellation window, capacity, and who confirms bookings.

For the developer to check:

13. Onslip: can the app read groups, products, prices, options, availability and opening hours? Can it create a waiting order, and does the POS notify us on accept, reject, ready and completed? How quickly and how reliably? What is the rate limit? This decides the live status design.
14. Viva: can the pre-authorization hold last longer than the shop answer window, and what is the maximum hold time? How is capture done after acceptance, can the amount be changed, and how fast is a release shown at the customer's bank?
15. 3-D Secure behavior in the Android app, in particular returning from the bank app, and which wallets are available (Google Pay) and whether Swish can work with hold-then-capture. Swish is very common in Sweden but may not support this model; if it is excluded, the Checkout screen should say "Card" clearly so customers do not look for it.
16. Firebase phone sign-in: current free-tier SMS quota, cost beyond it, and whether Sweden has extra restrictions. Decision needed on phone as required, optional or left out.
17. Where does order state live (Onslip, Viva and a backend)? A small backend is likely needed to hold the order, watch the timeout, release holds, and send FCM messages. The UX assumes the server is the source of truth and the app only displays it.
18. Does the menu need search in phase 1? Depends on menu size.
19. Saved cards: allowed in phase 1 or later?
20. Multi-shop: if Onslip partners with us, how are shops discovered (list, map, QR code at the shop)? Section 3 leaves room but does not design this.
21. Legal: Terms of service, privacy policy (GDPR, data stored, retention), consumer rules for holds and no-show fees, and the Google Play data safety form.

## 17. Suggested checks before release

- Walk every flow in section 9 on a real Android phone in Swedish and English.
- Force every payment outcome in section 11 in the Viva test environment and confirm the money line on screen matches the real state.
- Test kill-app-during-payment and airplane-mode-during-waiting.
- TalkBack, 200 percent font, dark mode and reduced motion on Order status, Checkout and Cart at minimum.
- Confirm that the Swedish copy has been reviewed by the shop owner.
