# AppsFlyer on Android

Android facts for AppsFlyer. Shared facts are in `appsflyer.md`, and platform
facts in `../android.md`.

## Detection

- **SDK dependency:** `com.appsflyer:af-android-sdk`. Besides the version
  sources in `../android.md`, its version can come from the BOM
  `com.appsflyer:af-android-sdk-bom` or a local `af-android-sdk*.aar`.
- **Companion artifacts:**
  - `com.appsflyer:purchase-connector`
  - `com.appsflyer:adrevenue` (legacy ad-revenue connector)
  - `com.appsflyer:oaid`
- **Fallback:** if no dependency is declared, app-owned `import com.appsflyer.`
  or `AppsFlyerLib` calls mean `source=code`, version `unknown`.

## Versions

- **Facts below cover 6.x and 7.x.** Audit other versions as the rubric's
  "SDK version" says.
- **Unknown version:** infer the family from the code.
  - 7.x: `registerSessionReadyListener`, or `start` with no `Context`.
  - 6.x: `start(context…)`, `waitForCustomerUserId`, or
    `registerValidatorListener`.
- **7.x package moves:** `AFInAppEventType`, `AFInAppEventParameterName`,
  `AppsFlyerConsent`, `AFPurchaseDetails`, `AFAdRevenueData`,
  `MediationNetwork` and `AppsFlyerConversionListener` moved to
  `com.appsflyer.share`.
- **6.x features in 7.x:** unless this file says otherwise, treat features
  added during 6.x as present in 7.x.

## Start

| Version | Initialise | Start |
|---|---|---|
| 6.x | `init(devKey, listener, context)` in the manifest's `Application.onCreate` | `start(context)`, `start(context, devKey)`, or `start(context, devKey, listener)`. A start deferred to an Activity (for consent) must pass the Activity. With the application context from an Activity, the SDK doesn't trigger. |
| 7.x | Same `init`. `init` sends no session. | Only `start()` or `start(listener)`. Call `registerSessionReadyListener` after `init`, and call `start()` from its callback. Without it the SDK logs `SessionReadyListener is not registered!` and sends no session. |

- **7.x setters don't persist** across restarts. Apply `setCustomerUserId`,
  `anonymizeUser`, `enableTCFDataCollection` and `setCurrencyCode` on every
  cold start, before `start()`.
- **Holds (`holds-released`):** a 6.x `waitForCustomerUserId(true)` needs a
  reachable `setCustomerIdAndLogSession`.
- **Switches (`data-not-switched-off`):** `stop(true, context)`,
  `anonymizeUser(true)` and `setDisableAdvertisingIdentifiers(true)`.

## Install attribution

- **Meta install referrer:** built into the SDK from 6.12.6. It reads the
  Meta App ID only from `<application>` meta-data:
  `com.facebook.sdk.ApplicationId`, or `com.appsflyer.FacebookApplicationId`
  with a string resource. There is no plugin, so `meta-app-id` doesn't apply.
- **Install Referrer (`play-install-referrer`):** in 6.x and 7.x, the app adds
  `com.android.installreferrer:installreferrer` itself, as AppsFlyer's install
  guide says. 7.x declares it as `compileOnly`.
- **AD_ID (`ad-id-kept`):** SDK 6.8.0+ merges the `AD_ID` permission (checked
  2026-11-09). Below 6.8.0, an app targeting Android 13 (API 33) or higher must
  declare `com.google.android.gms.permission.AD_ID` itself. Child-directed apps
  must strip it.

## Events

- **Sending:** `AppsFlyerLib.getInstance().logEvent(context, name, values)`.
  The constants are `AFInAppEventType.*` and `AFInAppEventParameterName.*`.
- **Recommended event `code`:**
  `AppsFlyerLib.getInstance().logEvent(context, AFInAppEventType.COMPLETE_REGISTRATION, mapOf(AFInAppEventParameterName.REGISTRATION_METHOD to <method>))`

## Purchases

- **Receipt validation:** `validateAndLogInAppPurchase`. In 6.x V1 it takes
  price and currency as strings. The `AFPurchaseDetails` overload has no
  revenue or currency.
- **Purchase Connector:** `PurchaseClient.Builder(context, Store.GOOGLE).build()`,
  then `startObservingTransactions()`.
  - **Revenue logging (`connector-logs-revenue`):** its store must match the
    build's store, and it logs only the purchase types turned on in the
    builder: `logSubscriptions(true)` for subscriptions and
    `autoLogInApps(true)` for in-app purchases. Both are off by default.
  - **One path (`one-purchase-path`):** with the connector, the app doesn't
    also send `af_purchase` with revenue or call `validateAndLogInAppPurchase`.
- **Sandbox (`validation-production`):** the connector's `setSandbox(true)`
  outside debug-only code.

## Ad revenue

- **6.15.0+:** `logAdRevenue(AFAdRevenueData(network, mediation, currency, revenue), params)`.

## Deep links

- **6.x:**
  - Call `subscribeForDeepLink(DeepLinkListener)` before `start`
    (`link-handler-before-start`).
  - A reused deep-link activity must call `setIntent(intent)` in
    `onNewIntent`, or pass the intent with
    `performOnDeepLinking(intent, context)` (6.3.1+).
- **7.x:**
  - `subscribeForDeepLink(com.appsflyer.share.deeplink.DeepLinkListener)`, plus
    `setDeepLinkTimeout`.
  - A delayed start uses `performDeepLinking(url, shouldTriggerSession)`.
- **Deferred links:** `onConversionDataSuccess` on the
  `AppsFlyerConversionListener` passed to `init`.

## Checklist wording

- Add Meta's install referrer decryption key in the AppsFlyer Meta ads
  integration. It decodes Meta's data in the Google Play Install Referrer.

## Sources

- [Integrate SDK 6.x](https://dev.appsflyer.com/hc/docs/integrate-android-sdk) and [7.x](https://dev.appsflyer.com/hc/docs/integrate-android-sdk-7)
- [DMA consent](https://dev.appsflyer.com/hc/docs/android-send-consent-for-dma-compliance)
- [Purchase Connector 6.x](https://dev.appsflyer.com/hc/docs/purchase-connector-android) and [7.x](https://dev.appsflyer.com/hc/docs/purchase-connector-android-7)
- [Deep linking](https://dev.appsflyer.com/hc/docs/dl_android_unified_deep_linking)
