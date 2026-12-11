# AppsFlyer

AppsFlyer facts that hold on Android and iOS. Detection, start and API
signatures are in `appsflyer-android.md` and `appsflyer-ios.md`.

## Events

- **Purchase event:** `af_purchase`, with `af_revenue` (a number in major
  units), `af_currency` (ISO-4217) and `af_order_id`. Without `af_currency`,
  AppsFlyer records the purchase as USD.
- **First paid subscription:** `af_purchase`, or `af_subscribe` with
  `af_revenue`, satisfies `purchase-sent`.
- **Revenue:** `af_revenue` is the only parameter AppsFlyer counts as revenue.
  If a subscription payment sends both `af_purchase` and `af_subscribe`, only
  one of them should carry `af_revenue`.
- **Not purchase sends:** `af_ad_revenue`, `logAdRevenue`, and revenue sent
  from a paid-impression callback.
- **Meta mapping:** AppsFlyer forwards events through the event mapping in its
  Meta ads integration (`event-mapping`). `purchase-event-name` applies.
- **Event inventory:** use the wire names, such as `af_purchase` and
  `af_revenue`. Names starting with `af_` are `kind=standard`.

### Standard events

| Meta event | AppsFlyer event | Parameters |
|---|---|---|
| CompleteRegistration | `af_complete_registration` | `af_registration_method` |
| AddToCart | `af_add_to_cart` | `af_content_id`, `af_content_type`, `af_quantity`, `af_price`, `af_currency` |
| InitiateCheckout | `af_initiated_checkout` | `af_content_id`, `af_content_type`, `af_quantity`, `af_price`, `af_currency` |
| Subscribe | `af_subscribe` | `af_revenue`, `af_currency` |
| StartTrial | `af_start_trial` | `af_price`, `af_currency` |
| ViewContent | `af_content_view` | `af_content_id`, `af_content_type`, `af_price`, `af_currency` |
| Search | `af_search` | `af_search_string`, `af_content_type` |
| AddToWishlist | `af_add_to_wishlist` | `af_content_id`, `af_content_type`, `af_price`, `af_currency` |
| AddPaymentInfo | `af_add_payment_info` | `af_success` |
| CompleteTutorial | `af_tutorial_completion` | `af_tutorial_id`, `af_success` |
| LevelAchieved | `af_level_achieved` | `af_level`, `af_score` |
| AchievementUnlocked | `af_achievement_unlocked` | `af_description` |
| SpentCredits | `af_spent_credits` | `af_price`, `af_content_type` |
| Rate | `af_rate` | `af_rating_value`, `af_content_id` |

## Purchases

- **Purchase paths (`one-purchase-path`):**
  - **Manual:** an `af_purchase` `logEvent`.
  - **Receipt validation:** `validateAndLogInAppPurchase`, which logs
    `af_purchase` itself.
  - **Purchase Connector:** observes store transactions and logs them itself.
- **Dedup (`purchase-once`):** a readable guard on order IDs or purchase tokens
  counts.

## Ad revenue

- **6.15.0+:** `logAdRevenue` with `AFAdRevenueData`. The SDK doesn't
  deduplicate impressions.
- **Legacy ad-revenue connector:** `AppsFlyerAdRevenue` also sends ad revenue.
- **Event inventory:** name it `af_ad_revenue`. List the `AFAdRevenueData`
  fields and the extra keys as its parameters.

## Consent

From 6.13.0, call one of these before `start`:
- `setConsentData(AppsFlyerConsent(...))`;
- `enableTCFDataCollection(true)`, with a TCF v2.2 or v2.3 CMP.

For older versions, suggest upgrading.

## Deep links

- **Deferred links from Meta ads (`deferred-links`):** unified deep linking
  misses them. Handle them in `onConversionDataSuccess`, when `af_status` is
  `"Non-organic"` and `is_first_launch` is true. Route each link once.

## Checklist wording

- Map `af_purchase` to Purchase, with revenue forwarding, in AppsFlyer's Meta
  event mapping.
- For in-app ads, map `af_ad_revenue` to AdImpression, with ROI360 ad revenue
  enabled.
- Map every other event the app sends, and each recommended event, to its Meta
  event in the same mapping (`event-mapping`).
- With the Purchase Connector, confirm it runs in production and the store
  credentials are set in AppsFlyer's revenue settings.

## Sources

- [Meta ads integration](https://support.appsflyer.com/hc/en-us/articles/207033826-Meta-ads-integration-with-AppsFlyer)
- [Meta ads event mapping](https://support.appsflyer.com/hc/en-us/articles/4410480904081-Meta-ads-in-app-event-mapping)
- [Ad revenue](https://dev.appsflyer.com/hc/docs/ad-revenue-1)
