# Adjust on Android

Android facts for Adjust. Shared facts are in `adjust.md`, and platform facts
in `../android.md`.

## Detection

- **Core dependency:** `com.adjust.sdk:adjust-android`, from any version source
  listed in `../android.md`.
- **Plugins aren't the core SDK.** A dependency on only
  `adjust-android-webbridge` or a plugin is not a native integration without
  the core SDK or app-owned SDK calls.
- **Fallback:** if no dependency is declared, app-owned imports of
  `com.adjust.sdk.Adjust`, `AdjustConfig` or `AdjustEvent` mean `source=code`,
  version `unknown`. An app-owned class that happens to be named `Adjust` is
  not the SDK.

## Versions

- **Facts below are for v5,** checked against Adjust's documentation on
  2026-10-19 for 5.0.0 to 5.8.0. Audit other versions as the rubric's "SDK
  version" says.
- **v4** starts with `Adjust.onCreate(config)` and reports sessions through
  `Adjust.onResume()` and `Adjust.onPause()`. That is a start.

## Start

- **Initialisation (`start-every-launch`):** `Adjust.initSdk(config)`, from
  `Application.onCreate` or another readable early-startup mechanism. The SDK
  reports sessions itself.
- **Environment (`production-environment`):**
  `AdjustConfig.ENVIRONMENT_PRODUCTION` or `ENVIRONMENT_SANDBOX`.
- **First-session delay (`holds-released`):** `config.enableFirstSessionDelay()`
  and `Adjust.endFirstSessionDelay()`.

## Install attribution

- **Meta install referrer (`meta-app-id`):** the plugin
  `com.adjust.sdk:adjust-android-meta-referrer` reads it. The plugin needs
  `config.setFbAppId(appId)` before init, on the config that is initialised.
- **Google Play builds that collect the advertising ID:** assume collection is
  allowed unless the project removes `AD_ID` or states a no-ID policy.
  - The Install Referrer library must ship (`play-install-referrer`).
  - The advertising-ID library must ship, and the effective `AD_ID` permission
    must exist on targetSdk 33+ (`ad-id-kept`). The core SDK bundles the
    permission.

## Events

- **Sending:** `AdjustEvent(eventToken)` and `Adjust.trackEvent(event)`.
  Partner parameters: `event.addPartnerParameter(key, value)`.
- **Recommended event `code`:**
  `val event = AdjustEvent("<token>"); event.addPartnerParameter("fb_registration_method", <method>); Adjust.trackEvent(event)`

## Purchases

- **Verification:** `Adjust.verifyAndTrackPlayStorePurchase(event, callback)`
  sends and verifies. `Adjust.verifyPlayStorePurchase(purchase, callback)` only
  verifies.
- **Dedup:** `AdjustEvent.setDeduplicationId(transactionId)`.

## Ad revenue

- **Sending:** `AdjustAdRevenue(source)`, then `setRevenue(amount, currency)`,
  then `Adjust.trackAdRevenue(adRevenue)`.

## Consent

- `Adjust.trackThirdPartySharing(AdjustThirdPartySharing)` and
  `Adjust.trackMeasurementConsent`.

## Deep links

- **Direct links (`links-forwarded`):** `AdjustDeeplink` with
  `processAndResolveDeeplink`, or `processDeeplink` when short links don't need
  resolving. Forward the original link on cold starts, and on warm starts where
  an existing activity can receive a new intent.
- **Deferred links (`deferred-links`):**
  `config.setOnDeferredDeeplinkResponseListener`.

## Sources

- [Android integration](https://dev.adjust.com/en/sdk/android)
- [Events, revenue and deduplication](https://dev.adjust.com/en/sdk/android/features/events)
- [Play purchase verification](https://dev.adjust.com/en/sdk/android/features/purchase-verification)
- [First-session delay](https://dev.adjust.com/en/sdk/android/features/first-session-delay)
- [Privacy](https://dev.adjust.com/en/sdk/android/features/privacy)
- [Ad revenue](https://dev.adjust.com/en/sdk/android/features/ad-revenue)
- [Deep links](https://dev.adjust.com/en/sdk/android/features/deep-links/direct)
- [Meta Install Referrer plugin](https://dev.adjust.com/en/sdk/android/plugins/meta-referrer-plugin)
