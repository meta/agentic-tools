# Adjust on iOS

iOS facts for Adjust. Shared facts are in `adjust.md`, and platform facts in
`../ios.md`.

## Detection

- **CocoaPods:** the pod `Adjust`. Its module is `AdjustSdk`.
- **Swift Package Manager:** the package `github.com/adjust/ios_sdk`, with its
  `AdjustSdk` product linked to the app target.
- **Carthage:** `adjust/ios_sdk` in `Cartfile.resolved`.
- **Web bridge only:** `AdjustWebBridge` without app-owned native SDK calls is
  not a native integration.
- **Fallback:** if no dependency is declared, an app-owned `import AdjustSdk`,
  `import Adjust` (v4), `ADJConfig` or `Adjust.initSdk` means `source=code`,
  version `unknown`.

## Versions

- **Facts below are for v5,** checked against the SDK's changelog on
  2026-11-06 for 5.0.0 to 5.8.1. Audit other versions as the rubric's "SDK
  version" says.
- **v4** starts with `Adjust.appDidLaunch(config)`. That is a start.

## Start

- **Initialisation (`start-every-launch`):** `ADJConfig(appToken:environment:)`,
  then `Adjust.initSdk(config)` from `didFinishLaunchingWithOptions`. The SDK
  reports sessions on return to foreground itself.
- **Environment (`production-environment`):** `ADJEnvironmentProduction` or
  `ADJEnvironmentSandbox`.
- **First-session delay (`holds-released`):** `config.enableFirstSessionDelay()`
  and `Adjust.endFirstSessionDelay()`.
- **Switches (`data-not-switched-off`):**
  - `disableIdfaReading()`, `disableDeviceIdsReading()` and
    `disableSkanAttribution()`;
  - `disableFbIdReading()`: the SDK otherwise sends the Facebook SDK's
    anonymous ID, which Meta uses for matching;
  - `Adjust.disable()`.
- **Privacy states (`privacy-states-kept`):** `enableCoppaCompliance()` and
  `Adjust.gdprForgetMe()`.

## Events

- **Sending:** `ADJEvent(eventToken:)` and `Adjust.trackEvent(event)`. Partner
  parameters: `event?.addPartnerParameter(key, value:)`.
- **Recommended event `code`:**
  `let event = ADJEvent(eventToken: "<token>"); event?.addPartnerParameter("fb_registration_method", value: <method>); Adjust.trackEvent(event)`

## Purchases

- **Revenue:** `event.setRevenue(amount, currency:)`.
- **Verification:**
  `Adjust.verifyAndTrackAppStorePurchase(event, completionHandler:)` sends and
  verifies; the event needs `setTransactionId` and `setProductId`.
  `Adjust.verifyAppStorePurchase(ADJAppStorePurchase(transactionId:productId:), completionHandler:)`
  only verifies.
- **Dedup:** `event.setDeduplicationId(transactionId)`. The SDK remembers the
  last 10 IDs unless `eventDeduplicationIdsMaxSize` says otherwise.

## Ad revenue

- **Sending:** `ADJAdRevenue(source:)`, then `setRevenue(amount, currency:)`,
  then `Adjust.trackAdRevenue(adRevenue)`.

## Consent

- `Adjust.trackThirdPartySharing(ADJThirdPartySharing(isEnabled:))` and
  `Adjust.trackMeasurementConsent(_:)`.

## iOS measurement

- **ATT prompt (`att-requested`):** `Adjust.requestAppTrackingAuthorization` or
  Apple's `ATTrackingManager.requestTrackingAuthorization`. Either counts.
- **Waiting (`att-requested`):** `config.attConsentWaitingInterval` (seconds, up
  to 360) makes the SDK wait for the ATT answer before sending the first data. A
  prompt with no wait, where init runs before the answer, breaks
  `att-requested`.
- **`disableAppTrackingTransparencyUsage()`** stops the SDK reading ATT status.
- **SKAN:** the SDK handles SKAdNetwork by default.
- **App AEM:** forward links with `Adjust.processDeeplink(ADJDeeplink(deeplink: url))`
  so `campaign_ids` reach Adjust (`links-forwarded`).

## Deep links

- **Direct links (`links-forwarded`):** `Adjust.processDeeplink(_:)`, or
  `Adjust.processAndResolveDeeplink(_:withCompletionHandler:)` for short
  links, from every entry point listed in `../ios.md`.
- **Deferred links (`deferred-links`):** `adjustDeferredDeeplinkReceived(_:) ->
  Bool` on the config's `delegate`.

## Checklist wording

- Confirm App AEM is on for the Meta integration in Adjust, and that SKAN
  conversion values are configured.

## Sources

- [iOS integration](https://dev.adjust.com/en/sdk/ios)
- [Migrating from v4 to v5](https://dev.adjust.com/en/sdk/ios/migration/v4-to-v5)
- [ATT](https://dev.adjust.com/en/sdk/ios/features/att/)
- [First-session delay](https://dev.adjust.com/en/sdk/ios/features/first-session-delay)
- [Privacy](https://dev.adjust.com/en/sdk/ios/features/privacy)
- [Ad revenue](https://dev.adjust.com/en/sdk/ios/features/ad-revenue)
- [SDK changelog](https://github.com/adjust/ios_sdk/blob/master/CHANGELOG.md)
