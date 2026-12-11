# AppsFlyer on iOS

iOS facts for AppsFlyer. Shared facts are in `appsflyer.md`, and platform
facts in `../ios.md`.

## Detection

- **CocoaPods:** the pod `AppsFlyerFramework`, with subspecs `/Main`,
  `/Dynamic` and `/Strict`.
  - `/Strict` collects no IDFA, so `att-requested` doesn't apply to it.
- **Swift Package Manager:** a repository URL containing
  `github.com/AppsFlyerSDK/AppsFlyerFramework`, including the `-Static`,
  `-Dynamic` and `-Strict` repositories. Its `AppsFlyerLib` product must be
  linked to the app target.
- **Carthage:** a `binary` line ending in `appsflyer-ios.json` or
  `appsflyer-strict.json` in `Cartfile.resolved`.
- **Manual framework:** `AppsFlyerLib.framework` or `AppsFlyerLib.xcframework`,
  version unresolved.
- **Fallback:** if no dependency is declared, an app-owned `import AppsFlyerLib`,
  `#import <AppsFlyerLib/AppsFlyerLib.h>`, `AppsFlyerLib.shared()` or
  `[AppsFlyerLib shared]` means `source=code`, version `unknown`.
- **Companions:** the Purchase Connector (the pod `PurchaseConnector`, or the
  `appsflyer-apple-purchase-connector` package), the legacy
  `AppsFlyer-AdRevenue` pod, and the Facebook SDK.

## Versions

- **Facts below cover 6.x and 7.x.** Audit other versions as the rubric's
  "SDK version" says.
- **Unknown version:** infer the family from the code.
  - 7.x: `initialize(devKey:appId:)` or `registerSessionReadyListener`.
  - 6.x: assigning `appsFlyerDevKey`, or calling `waitForATTUserAuthorization`.

## Start

| Version | Initialise | Start |
|---|---|---|
| 6.x | Assign `appsFlyerDevKey` and `appleAppID` (no `id` prefix) in `didFinishLaunchingWithOptions`. | `start()` from the return-to-foreground entry point (see `../ios.md`). |
| 7.x | Call `initialize(devKey:appId:)` once in `didFinishLaunchingWithOptions`, before any other SDK call. The credential properties are read-only. | Call `registerSessionReadyListener` after `initialize`, and call `start()` inside it, directly or through a coordinator that waits for ATT or consent. The listener fires once per foreground. |

- **6.x on every foreground (`start-every-launch`):** the SDK sends a session
  only when `start()` runs in the became-active event, so call it on every
  return to foreground. A guard that runs `start()` once per launch or per scene
  misses returns from background.
- **6.x in a scene app:** a `start` only in the app delegate's
  `applicationDidBecomeActive` never runs (`start-every-launch`).
- **7.x order:** `initialize`, then `handleLaunchOptions(launchOptions)`, then
  `registerSessionReadyListener`, then `start()` from the listener. A
  `start()` outside the listener, or a listener registered after `start` or
  before `initialize`, breaks `start-every-launch`.
- **Credentials (`credentials-set`, `credentials-format`):** 6.x assigns both
  properties; 7.x calls `initialize(devKey:appId:)`. `appleAppID` is the number
  only, without the `id` prefix.
- **Switches (`data-not-switched-off`):** `isStopped`, `anonymizeUser` and
  `disableAdvertisingIdentifier`.

## Events

- **Sending:** `logEvent(_:withValues:)`, or
  `logEvent(name:values:completionHandler:)`. The constants are `AFEvent*`
  (`AFEventPurchase`) and `AFEventParam*` (`AFEventParamRevenue`,
  `AFEventParamCurrency`, `AFEventParamOrderId`).
- **Event inventory `source`:** `logEvent`, `validateAndLogInAppPurchase` or
  `connector`.
- **Recommended event `code`:**
  `AppsFlyerLib.shared().logEvent(AFEventCompleteRegistration, withValues: [AFEventParamRegistrationMethod: <method>])`

## Purchases

- **Purchase Connector:** `PurchaseConnector.shared()`, then
  `startObservingTransactions()`.
  - It logs nothing until `autoLogPurchaseRevenue` is set
    (`connector-logs-revenue`).
  - StoreKit 2 apps call `setStoreKitVersion(.SK2)`.
- **Sandbox (`validation-production`):** `useReceiptValidationSandbox = true`,
  or the connector's `isSandbox = true`, outside `#if DEBUG`.

## Ad revenue

- **6.15.0+:** `logAdRevenue(_:additionalParameters:)` with `AFAdRevenueData`.

## iOS measurement

- **Waiting for the ATT answer (`att-requested`):**
  - 6.x: `waitForATTUserAuthorization(timeoutInterval:)` before `start`.
  - 7.x: `waitForATTUserAuthorization` no longer delays `start`. The app's own
    code must call `start()` after the answer.
- **SKAN:** `disableSKAdNetwork` stays `false` unless intended
  (`data-not-switched-off`).

## Deep links

- **Delegate (`link-handler-before-start`):** set `deepLinkDelegate` after the
  credentials or `initialize`, and before `start`.
- **Forwarding (`links-forwarded`):** send universal links to
  `continue(_:restorationHandler:)` and URL schemes to `handleOpen(_:options:)`,
  from every entry point listed in `../ios.md`. App-delegate handlers don't
  cover a scene app.
- **7.x with universal links:** call `handleLaunchOptions(launchOptions)` before
  `registerSessionReadyListener`.
- **Deferred links:** `onConversionDataSuccess` on the `delegate`
  (`AppsFlyerLibDelegate`).

## Checklist wording

- The Apple app ID passed to the SDK matches the app in AppsFlyer, and the
  AppsFlyer–Meta integration is on.
- With App AEM, turn on **Re-engagement attribution** and **Advanced data
  sharing** in AppsFlyer. S2S events must carry the device IP and IDFV.
- Set `NSAdvertisingAttributionReportEndpoint` to
  `https://appsflyer-skadnetwork.com/`, and configure the SKAN conversion-value
  schema in AppsFlyer.

## Sources

- [Integrate SDK 6.x](https://dev.appsflyer.com/hc/docs/integrate-ios-sdk)
- [SDK reference](https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib) and [release notes](https://dev.appsflyer.com/hc/docs/ios-release-notes)
- [Migrate to 7.x](https://dev.appsflyer.com/hc/docs/migrate-ios-sdk-to-v7)
- [Sending events (7.x)](https://dev.appsflyer.com/hc/docs/sending-events-ios-7)
- [Validate and log purchases](https://dev.appsflyer.com/hc/docs/validate-and-log-purchase-ios) and [Purchase Connector](https://dev.appsflyer.com/hc/docs/purchase-connector-ios)
- [DMA consent](https://dev.appsflyer.com/hc/docs/ios-send-consent-for-dma-compliance) and [for 7.x](https://dev.appsflyer.com/hc/docs/ios-send-consent-for-dma-compliance-7)
- [Meta ads AEM for iOS](https://support.appsflyer.com/hc/en-us/articles/19228737402129-Meta-Ads-Aggregate-Event-Measurement-AEM-for-iOS)
