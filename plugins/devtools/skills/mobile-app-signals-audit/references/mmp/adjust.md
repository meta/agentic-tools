# Adjust

Adjust facts that hold on Android and iOS. Detection, start and API signatures
are in `adjust-android.md` and `adjust-ios.md`.

## Start

- **Late start (`start-every-launch`):** initialising after a user action, or
  behind a condition that can be skipped, breaks `start-every-launch` unless it
  is a required privacy gate.
- **Environment (`production-environment`):** production or sandbox, set on the
  config.
- **First-session delay (`holds-released`):** from v5.3.0,
  `enableFirstSessionDelay()` needs a reachable `endFirstSessionDelay()` after
  init. Don't infer the order of a release that happens only before init.
- **Privacy states (`privacy-states-kept`):** disabled tracking, child-directed
  settings, erasure requests and denied sharing are intentional.

## Events

- **Event tokens:** each event is a token created in the Adjust dashboard, and
  its Meta event is set per token in Adjust's Meta partner settings.
  - Don't require a literal purchase name. `purchase-event-name` doesn't apply.
  - Put the token-to-Meta-event mapping in the `event-mapping` checklist item.
- **Revenue:** `setRevenue(amount, currency)` on the same event, before the
  send. The amount is in major units, and the currency is ISO-4217.
  - Callback or partner parameters named `revenue`, `_valueToSum` or `currency`
    don't replace `setRevenue`. A purchase without it breaks `value-positive`.
- **First paid subscription:** a token event with `setRevenue` satisfies
  `purchase-sent`. The subscription APIs (`trackPlayStoreSubscription`,
  `trackAppStoreSubscription`) report revenue to Adjust but don't count as a
  purchase send. Add a checklist item to confirm whether Adjust forwards them to
  Meta.
- **Event inventory:**
  - An event's name is its token, with `kind=custom`.
  - Ad revenue is named `ad_revenue`, with `kind=standard`.
  - Parameter keys: `revenue`, `currency` and `deduplication_id` for the
    native fields, plus the callback and partner parameter keys.

### Standard events

Recommended events use `<token>` as the token in `code` and name the Meta
event in `meta_event`. Use `setRevenue` only on real revenue. Send the other
parameters as partner parameters, named as Meta names them.

| Meta event | Adjust event | Partner parameters |
|---|---|---|
| CompleteRegistration | `<token>` | `fb_registration_method` |
| AddToCart | `<token>` | `fb_content_id`, `fb_content_type`, `fb_num_items`, `fb_currency` |
| InitiateCheckout | `<token>` | `fb_content_id`, `fb_num_items`, `fb_currency` |
| Subscribe | `<token>` | `fb_currency` |
| StartTrial | `<token>` | `fb_currency` |
| ViewContent | `<token>` | `fb_content_id`, `fb_content_type`, `fb_currency` |
| Search | `<token>` | `fb_search_string`, `fb_content_type` |
| AddToWishlist | `<token>` | `fb_content_id`, `fb_currency` |
| AddPaymentInfo | `<token>` | `fb_success` |
| CompleteTutorial | `<token>` | `fb_content_id`, `fb_success` |
| LevelAchieved | `<token>` | `fb_level` |
| AchievementUnlocked | `<token>` | `fb_description` |
| SpentCredits | `<token>` | `fb_content_type` |
| Rate | `<token>` | `fb_content_id` |

## Purchases

- **Purchase verification:** "verify and track" sends and verifies. "Verify"
  alone only verifies; check its callback for a send.
- **Dedup (`purchase-once`):** `setDeduplicationId(transactionId)` on the event,
  or a readable transaction guard. A product ID or a reused constant isn't
  unique.
- **Other paths (`one-purchase-path`):** Adjust's dedup doesn't deduplicate
  against the Facebook SDK or a backend.

## Ad revenue

- **Sending:** an ad-revenue object with a source string (such as
  `applovin_max_sdk` or `admob_sdk`), `setRevenue(amount, currency)`, then
  `trackAdRevenue`.

## Consent

- **APIs:** `trackThirdPartySharing`, with granular options where a partner
  needs them, and `trackMeasurementConsent`.
- **Not consent:** the ATT status, a no-op marker, or a helper name.
- **With first-session delay:** apply the choice, then end the delay.

## Deep links

- **Deferred links (`deferred-links`):** the deferred deep-link callback returns
  a `Bool`.
  - `false` means the app must handle or store the link.
  - `true` asks the SDK to open the link.
  - A missing callback alone doesn't prove the link is dropped.

## Checklist wording

- **Integration setup:** confirm the Adjust–Meta integration, the Meta App ID,
  and that Adjust is selected as a data source in Meta Events Manager. If the
  app has purchases, also confirm the token mapping to Purchase and **In-app
  revenue (from in-app purchases)** sharing.
- **Partner parameters:** confirm that Adjust's Meta integration forwards the
  `fb_` partner parameters of each event.
- **Ad revenue:** for in-app ads, turn on **Ad revenue (from ad views)**
  sharing and **Enable AdImpression Mapping**. Without that mapping, Adjust
  sends ad revenue as `fb_mobile_purchase`.
- **Both Facebook SDK and Adjust report payments:** verify the Preferred
  Connection Method and partner deduplication in Events Manager.
- **Deep links:** verify domain association, the dashboard app scheme, and
  cold and warm starts on a device.

## Sources

- [Meta integration](https://help.adjust.com/en/article/facebook)
