# What good app events look like for Meta

This rubric applies to every MMP and platform. Platform facts are in
`android.md` and `ios.md`. SDK facts are in `mmp/<mmp>.md` and
`mmp/<mmp>-<platform>.md`. "The SDK" means the MMP SDK the app uses.

Severities and verifiability are set only here. Platform and MMP files name
the rule a fact belongs to, never a severity.

## How to read a rule

Each rule is one bullet: its ID in backticks, `**What must be true.**`,
details, then the severity in bold, for example **Warning, heuristic.**
Each section opens with a *Why:* line. When a case fits no rule exactly, use
that goal to choose the nearest rule, `OTHER`, or a checklist item.

- **Severity:**
  - **Critical:** Meta gets no data, or wrong values, for installs or
    purchases.
  - **Warning:** measurement is degraded or at risk.
  - **Info:** worth knowing, but not a defect in code.
- **Verifiability:** a finding is `verified` unless its rule says heuristic.
  - No caller exists in app-owned code, shown by a project-wide search:
    verified.
  - A caller exists but runtime may skip it, or the finding depends on an
    assumption: heuristic.
  - In a generic audit (`generic.md`), a finding that depends on how the SDK
    behaves, rather than on the app's own code and values, is heuristic.
- **Not a finding:** rules marked this way only add a suggestion or a
  checklist item.
- **Finding `id` and `check`:** the rule ID, for example `value-major-units`,
  and the check in its section heading. Where a section has two checks, the rule
  names its own. Use `OTHER` for the last section.

## Definitions

- **Findings are about the normal success path in code that ships.** Problems
  that happen only on an error path, values you can't confirm from code
  (placeholders, build-time values) and code that never runs go in the
  checklist, not in findings. Code that never runs has no caller and isn't
  registered as a callback. A callback the app registers with an SDK, such as
  an ad's revenue listener or a purchase listener, runs when the SDK fires it,
  even if what triggers it isn't visible in code.
- **App-owned code:** the app's own source and configuration that ship in the
  release build. Vendor SDK sources, samples, tests and debug-only code are not
  app-owned. Platform files list paths that are never app-owned.
- **Effective setup:** what ships: the merged manifest, resolved dependencies
  and build settings. The MMP file says what the SDK bundles itself; don't
  report it missing. A finding that depends on a library being absent is
  heuristic, unless the project includes a lockfile, dependency report or
  merged-manifest record that proves it.
- **Completed payment:** the point where the app learns that a payment
  succeeded, such as a purchase callback in a purchased or verified state, or
  a server confirmation.
  - Not completed payments: checkout or "in progress" screens, and payments
    finished inside a third-party provider, such as an external checkout or a
    crypto on-ramp. The app checking the provider's status, by polling or on a
    success screen, isn't a completion callback.
  - Payments finished inside a third-party provider aren't purchases for Meta.
    Don't raise purchase findings or checklist items for them, and don't
    recommend sending them as purchases.
  - Payments from a balance the user paid into the app (a wallet, card or
    credit balance) that the app's server confirms are completed payments. The
    value is what the user pays the app, such as a fee or a plan price.
  - Credit the user didn't pay for, such as a grant, a promotion or a reward,
    isn't a payment. Spending it isn't a purchase: recommend SpentCredits
    instead.
  - When several code paths observe the same completion, report one finding,
    cite one path, and list the others in `also_at`.
- **Subscription:** a first paid subscription that the store confirms is a
  completed payment. Sending the MMP's purchase event, or its subscription event
  with revenue (the MMP file says which), satisfies `purchase-sent`. Renewals
  and free trials are not purchases.
- **Purchase send:** a send is a purchase when its event name is the MMP's
  purchase event, it runs from a completed-payment handler, or a literal event
  name carries the MMP's revenue or currency parameter.
  - Sends from an ad-revenue callback are ad revenue (`AD_REVENUE`).
  - A dynamic event name with revenue is ambiguous: list it in the event
    inventory without a purchase finding.
- **Unused helpers:** a purchase or ad-revenue helper that no running code
  calls is code that never runs; a completed-payment path that never reaches it
  is `purchase-sent`.
- **EEA/UK signal:** app-owned code or dependencies that handle EEA/UK users,
  such as a consent management platform (Google UMP, a TCF CMP), DMA-specific
  code, or EEA/UK region gating. A comment or a string is not a signal.
- **Placeholder values:** credentials or IDs that look like placeholders
  (`PLACEHOLDER`, `your-dev-key`, repeated or sequential digits) or that are
  injected at build time. Don't raise `credentials-set` or `meta-app-id` for
  them; add a checklist item to confirm that real values ship.
- **Target store:** on Android, assume Google Play unless the project shows
  another store, such as store flavors or Amazon or Huawei SDKs. On iOS, the
  App Store. Say which store and flavor you audited, in `analysis_mode`.
- **Deep-link handling:** link intent filters, URL handlers, an MMP deep-link
  listener, or code that routes links. If the app declares no link intent
  filters or URL handlers, `links-forwarded` and `link-handler-before-start`
  don't apply. If it has no deep-link handling at all, `deferred-links` is a
  checklist item, not a finding.
  - A filter or handler that accepts every http or https URL, with no host,
    makes the app a browser for web links. Those links aren't campaign links,
    and `links-forwarded` doesn't apply to them.
- **SDK version:** audit every version. Find the version that ships, using
  the MMP file. If it can't be resolved, add a checklist item to confirm it.
  - Rules whose facts don't depend on the version apply as written.
  - A fact the MMP file ties to a version, such as "from 6.8.0", uses the
    version that ships. If that version is unresolved, the finding is heuristic
    and says which version you assumed.
  - When the app uses an older or newer API than the MMP file describes,
    recognise its start, event and link calls from the code. Findings that rely
    on that API's behaviour are heuristic.
  - Never report a call as missing when the app's SDK version doesn't have it.
- **Store housekeeping:** acknowledging, consuming or finishing a store
  purchase is the store's requirement, not Meta's. When it's missing, add a
  checklist item, not a finding.

## The SDK starts reliably — `SDK_NOT_STARTED_RELIABLY`

*Why:* installs, sessions and every later event depend on the SDK starting.

- `start-every-launch` **The SDK starts on every launch, in a way it accepts.**
  - Start from the launch entry point (the platform file names it), following
    the SDK's start contract in the MMP file. Initialising alone may send
    nothing.
  - Never started, started in a way the SDK ignores, or started only from an
    entry point the app's lifecycle never calls: **Critical.**
  - Started from a screen instead of the launch entry point: **Warning.**
  - Reachable only behind a remote flag, a user action or a skippable branch:
    **Warning, heuristic.**
  - Started from the launch entry point but asynchronously (a background
    thread, a coroutine, a lazy object, dependency injection) is fine when
    nothing can skip it. If a caught exception or a timeout can skip it
    silently: **Warning, heuristic.**
- `credentials-set` **The SDK gets its credentials** (dev key, app token, store
  app ID) before start. **Critical.**
- `credentials-format` **Each credential is in the form the MMP file gives**,
  such as a store app ID without a prefix. A credential in the wrong form isn't
  missing. **Warning.**
- `production-environment` **Production builds use the production environment**,
  not sandbox or test mode. A build type named `release` doesn't prove
  production distribution by itself. **Critical.**
- `holds-released` **Every hold is released.** If the app delays sending (a
  first-session delay, or waiting for consent or a user ID), every path must
  release it. **Critical.**
- `data-not-switched-off` **Data isn't switched off by accident.**
  - Unconditional stop, anonymise or "disable ad IDs" calls are fine only when
    they reflect a user's privacy choice or a child-directed app.
  - A sharing or tracking setting that defaults to off, when no app code ever
    turns it on, counts too.
  - **Warning, heuristic.**

Verify outside code:
- Debug logging is off in release.
- The SDK debug log shows a launch on cold start and after returning from
  background.

## Meta can attribute installs — `META_INSTALL_ATTRIBUTION`

*Why:* without these, Meta can't match installs to its ads.

- `meta-app-id` **An app that ships the Meta install referrer gives it the
  Meta App ID**, in the form the MMP file says. Raise this only when the app
  ships the MMP's Meta install referrer plugin and never passes the ID. Never
  recommend adding the Meta install referrer. **Warning.**
- `play-install-referrer` **Android, Google Play builds: the Google Play Install
  Referrer library ships.** **Warning, heuristic.**
- `ad-id-kept` **Android: the advertising ID is available.** On apps targeting
  Android 13 (API 33) or higher, the effective setup has the `AD_ID`
  permission, merged by the SDK or declared by the app, and neither it nor the
  ad-ID library is removed. If the target SDK can't be resolved, add a
  checklist item instead. If the removal looks intentional, such as a
  child-directed app, ask for confirmation instead of advising to restore it.
  - Removed in app-owned configuration: **Warning.**
  - Missing, with nothing in the project that merges it: another library could
    still add it, so **Warning, heuristic.**
- `no-manual-install` **Installs come only from the SDK start.** The app doesn't
  also send a manual "install" event. **Warning.**

Verify outside code:
- The app is registered in the MMP with the same store ID, and the MMP–Meta
  integration is on.
- Android: Meta's install referrer decryption key is set in the MMP's Meta
  integration, so the MMP can decode Meta's data in the Google Play Install
  Referrer.

## The right events are sent — `PURCHASE_NOT_SENT` and `EVENT_WRONG`, plus recommended events

*Why:* Meta optimises for the events it receives; installs alone limit campaigns
to install optimisation.

- `purchase-sent` **Every completed payment sends a purchase event**
  (`PURCHASE_NOT_SENT`). Payments include in-app purchases, checkout, first
  paid subscriptions and fees or prices charged to an in-app balance (see
  Definitions). Before you judge this rule, list every place the app charges
  the user: store billing calls, and server calls that charge a fee, an order
  or a plan. Search app-owned code for words such as `fee`, `price`, `order`,
  `plan`, `charge`, `checkout` and `invoice`, and follow each hit to where the
  app learns the payment succeeded. Check each one. Unused helpers don't count.
  **Critical.**
- `purchase-event-name` **Purchases use the MMP's purchase event**
  (`PURCHASE_NOT_SENT`). A purchase sent under another name may still reach Meta
  as Purchase through the MMP's Meta mapping, so add the mapping to the
  `event-mapping` checklist item. Doesn't apply where the MMP maps all events in
  its dashboard (the MMP file says so). **Warning, heuristic.**
- `events-correct` **Other events are right** (`EVENT_WRONG`). For events that
  running code sends for a flow in the `recommended-events` table, other than
  purchases:
  - Sent before the action finishes, such as registration when the screen
    opens rather than when sign-up succeeds, or Subscribe before the store
    confirms: **Warning, heuristic.**
  - Sent more than once for one action, such as from a screen that redraws, or
    CompleteRegistration on every launch: **Warning, heuristic.**
  - A value or currency it carries breaks `value-major-units` or `currency-iso`:
    **Warning.**
  - Its parameters carry personal data in clear text, such as an email address
    or phone number: **Warning.**
  - A custom name for a flow in the table isn't a finding: recommend the
    standard event (`recommended-events`) and add it to the `event-mapping`
    checklist item.
- `recommended-events` **Recommend the standard events the app should send.**
  Not a finding.
  - Find the app's business flows in running app-owned code, such as sign-up
    success, a product screen, add to cart, checkout, a subscription or trial
    start, or a level finished.
  - For each flow with no event, or only a custom event, recommend the Meta
    event from the table, with the MMP event name and parameter keys from the
    MMP file, and one line of code to add. Cite the flow's `file:line`.
  - The code uses only names that exist at that line. Write any other value as
    a `<placeholder>`.
  - If the app sends events through its own analytics wrapper, make the first
    recommendation a change to the wrapper so it can send standard names
    unchanged. Write the other recommendations as calls to the wrapper.
  - Only flows in the code today, and never personal data as parameters. Skip
    events the app already sends correctly.
  - If running code sends no events, or only custom events, add a suggestion
    that Meta can only optimize for installs, even when there's nothing to
    recommend.
  - Report each flow once: either as an `events-correct` finding or as a
    recommendation.

  | Meta event | Send when | Parameters | Priority |
  |---|---|---|---|
  | CompleteRegistration | Sign-up succeeds | registration method | high |
  | AddToCart | An item is added to the cart | content ID, content type, quantity, price, currency | high |
  | InitiateCheckout | Checkout starts | content IDs, quantity, price, currency | high |
  | Subscribe | The store confirms a paid subscription | price, currency | high |
  | StartTrial | The store confirms a free trial | price after the trial, currency | high |
  | ViewContent | A product, item or content screen opens | content ID, content type, price, currency | medium |
  | Search | The user submits a search | search string, content type | medium |
  | AddToWishlist | An item is saved for later | content ID, price, currency | medium |
  | AddPaymentInfo | Payment details are saved | success | medium |
  | CompleteTutorial | Onboarding or a tutorial finishes | tutorial ID, success | medium |
  | LevelAchieved | A game level is reached | level | medium |
  | AchievementUnlocked | A game achievement is unlocked | description | low |
  | SpentCredits | In-app currency is spent | price, content type | low |
  | Rate | The user rates the app or an item | rating | low |

  Purchase is covered by `purchase-sent`, and AdImpression by `AD_REVENUE`.
- `event-mapping` **Each event maps to a Meta event.** Not a finding. Add one
  checklist item listing each event the app sends, and each recommended event,
  with the Meta event to map it to in the MMP's Meta integration.

Verify outside code:
- The purchase event maps to Meta Purchase with revenue forwarding on, and the
  other events map as listed in `event-mapping`.

## Values and currency are correct — `PURCHASE_VALUE_WRONG`

*Why:* wrong values break ROAS reporting and value optimisation.

Check the values the code prepares for a purchase even when the send is
missing (`purchase-sent`), and say that they aren't sent yet. A value or
currency sent under a key the MMP doesn't read is missing. Report the value
and the currency as separate findings.

- `value-major-units` **The value is a number in major currency units**, not
  micros, cents or a display string. Convert store micros. **Critical.**
- `value-positive` **The value is finite and positive.** Zero, negative, NaN or
  missing. **Critical.**
- `value-from-transaction` **The value comes from the real transaction**, not a
  fixed amount, unless a fixed price is proven. If the fixed value also breaks
  `value-positive`, report only `value-positive`. **Warning, heuristic.**
- `currency-iso` **The currency is the transaction's ISO-4217 code.** Missing, a
  symbol, or localized. Some SDKs default a missing currency to USD.
  **Critical.**
- `currency-not-hardcoded` **The currency isn't hardcoded** when the transaction
  currency is available. If the fixed currency also breaks `currency-iso`,
  report only `currency-iso`. **Warning, heuristic.**
- `content-ids` **Catalog apps send content IDs** on ViewContent, AddToCart and
  Purchase. **Info.**
- `multi-item-total` **A purchase of several items sends the total**, unit price
  × quantity. Say the value looks wrong and ask the user to verify it.
  **Warning, heuristic.**

Verify outside code:
- One purchase per transaction, with the right value and currency, in Meta
  Test Events.
- When purchases or ad revenue are sent: confirm value-optimization readiness
  in Meta data (purchase count, distinct values, null currency, values that
  look like micros, duplicates).

## Each purchase is counted once, and only when paid — `PURCHASE_COUNT_WRONG`

*Why:* double counting or unpaid purchases inflate results and mislead
optimisation.

- `completed-only` **Only completed payments are sent.** Pending, failed,
  cancelled or unverified payments are not purchases. Verified when the code
  sends a transaction the store marks as unverified; heuristic otherwise,
  including pending purchases. **Warning.**
- `purchase-once` **Each payment is sent once**, with a transaction-unique key
  or a readable guard across retries, restores and renewals. A product ID, user
  ID or constant is not unique. **Warning, heuristic.**
- `one-purchase-path` **One reporting path per purchase:** the MMP manual event,
  the MMP purchase connector, receipt validation, the Facebook SDK, or the
  server. Two paths for the same payment with no proven dedup. **Warning,
  heuristic.**
- `validation-production` **Release builds validate purchases against
  production**, not sandbox. **Warning.**
- `connector-logs-revenue` **An automatic purchase connector logs revenue.** Its
  revenue logging is on, and it targets the store the build ships to.
  **Warning.**
- `automatic-purchases` **Purchases reported only automatically**, through a
  connector or the app's server, can't be checked in code. Add the connector
  checklist items. **Info.**

Verify outside code:
- With an automatic purchase connector: it runs in production, and its store
  credentials are set in the MMP's revenue settings.
- Facebook SDK automatic purchase logging is off when the MMP owns purchases,
  and the Preferred Connection Method in Events Manager names the owner.

## Ad revenue is reported correctly — `AD_REVENUE`

*Why:* apps with in-app ads need impression value for ad-revenue value
optimisation.

- `ad-revenue-sent` **Ads with a paid-impression callback send impression
  revenue** to the MMP. **Warning, heuristic.**
- `ad-value-valid` **The impression value is finite and not negative, with an
  ISO-4217 currency.** Zero and sub-cent values are normal. **Critical.**
- `ad-value-units` **The value uses the units the ad SDK gives**, converting
  micros where needed. The platform file lists each ad SDK's units.
  **Critical.**
- `ad-impression-once` **Each impression is reported once**, not through both
  the ad-revenue API and a revenue-bearing event. **Warning, heuristic.**
- `audience-network-direct` **Audience Network ads shown directly have no
  per-impression callback.** Not a finding; add a checklist item.

Verify outside code:
- The MMP maps ad revenue to Meta AdImpression, not Purchase.

## Consent is respected — `CONSENT`

*Why:* data sent without the user's choice may be dropped.

- `consent-before-start` **Consent is applied before the SDK sends data**, then
  any hold is released. Raise this when a consent call exists but runs after
  start. **Warning, heuristic.**
- `eea-consent` **EEA/UK users' GDPR/DMA consent reaches the SDK.** Raise this
  only when there's an EEA/UK signal, and cite it. A helper name or a CMP
  dependency isn't a consent call; look for the call that passes the user's
  choice. **Warning, heuristic.**
- `privacy-states-kept` **Privacy states are kept:** opt-out, child-directed,
  erasure and limited data use. Not a finding; never recommend overriding them.

Verify outside code:
- If the app has users in the EEA or UK, their consent reaches the SDK before
  start. Add this item when no consent call reaches the SDK and `eea-consent`
  isn't raised.

## iOS measurement works — `IOS_ATT` and `IOS_SKAN_AEM`

*Why:* on iOS 14.5 and later, measurement depends on ATT, SKAdNetwork and App
AEM.

- `att-requested` **ATT is requested while the app is active** (`IOS_ATT`),
  before the SDK starts or with the SDK waiting for the answer. No reachable
  request is verified; a request at the wrong time or with no wait is heuristic.
  **Warning.**
- `att-description` **The ATT usage description exists in the app target**
  (`IOS_ATT`) when the app has a reachable ATT request. An unreachable request
  with no description goes in the `att-requested` finding's remediation.
  **Critical.**
- `fb-advertiser-tracking` **The Facebook SDK's advertiser-tracking flag follows
  the real ATT status** (`IOS_ATT`), set after the prompt resolves and never
  left at its default. **Warning, heuristic.**
- `skan-ids` **Meta's SKAdNetwork IDs are declared** (`IOS_SKAN_AEM`) when the
  app shows Meta Audience Network ads. **Warning.**
- `aem-auto-setup` **A Facebook SDK in the app supports AEM Auto Setup**
  (`IOS_SKAN_AEM`). **Warning.**

Verify outside code:
- On a fresh install, the ATT prompt appears and the first launch request
  waits for the answer.
- The SKAdNetwork postback endpoint and App AEM are set up in the MMP.

## Deep links reach the SDK — `DEEP_LINKS`

*Why:* re-engagement attribution and App AEM need the campaign data carried in
deep links.

- `links-forwarded` **Every incoming link is forwarded to the SDK:** URL schemes
  and universal or App Links, on cold and warm starts, through every entry
  point. App AEM needs this to receive campaign IDs. **Warning.**
- `link-handler-before-start` **The SDK's deep-link handler is registered before
  start.** **Warning.**
- `deferred-links` **Deferred deep links are handled**, such as a first launch
  after install from a Meta ad: each is routed once and not dropped. Applies
  only when the app has deep-link handling (see Definitions). **Warning,
  heuristic.**

Verify outside code:
- Domain association, cold and warm starts on a device, and a deferred link
  after a fresh install from a Meta ad.

## Other — `OTHER_ATTRIBUTION_RISK`

A material install or purchase measurement risk not covered above, with
app-owned evidence. Set the severity by impact. **Heuristic.**
