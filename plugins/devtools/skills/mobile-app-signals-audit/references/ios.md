# iOS

Platform facts for native iOS apps. SDK-specific names are in the MMP file.

## Project and app target

- **Native iOS project:** an `*.xcodeproj/project.pbxproj` with an application
  target, meaning its `productType` is `com.apple.product-type.application`.
  - App extensions, test targets, watch apps and widgets are not the app.
  - A target named as a sample, demo or example app, such as `SdkExample`, is
    not the app.
  - Frameworks and local Swift packages the app links are part of the app.
- **Cross-platform apps:** Unity (`Unity-iPhone.xcodeproj`, `UnityFramework`,
  or `Assets/` with `ProjectSettings/`), Flutter (`pubspec.yaml` above `ios/`)
  and React Native (`react-native` in `package.json`).
  - When the app's native iOS code calls the MMP SDK directly, audit that code
    with the MMP file.
  - When the MMP is called only from C#, Dart or JavaScript, run a generic
    audit (`generic.md`).
- **Language:** `swift`, `objc` or `swift-objc`, from the app-owned files that
  call the SDK.
- **Not evidence:** `Pods/`, `Carthage/`, `DerivedData/`, `.build/`,
  `SourcePackages/`, `build/`, `xcuserdata/`, framework bundles and vendored
  SDK source.
- **Code inside `#if DEBUG`** doesn't ship in release.

## Dependencies

- **CocoaPods:**
  - The version in `Podfile.lock` is resolved.
  - Without a lockfile, an exact `Podfile` pin is resolved. `~>`, `>=` or no
    requirement is unresolved.
  - A pod declared only in a test target's block doesn't ship.
- **Swift Package Manager:**
  - The package's product must be linked to the app target.
  - The pin's `state.version` in `Package.resolved` is resolved. So is
    `kind = exactVersion` in `project.pbxproj`.
  - Ranges, branches and revisions are unresolved.
- **Carthage:** the version in `Cartfile.resolved`.
- **Manually added framework:** version unresolved.

## Info.plist and entitlements

- Read the file named by `INFOPLIST_FILE`. When
  `GENERATE_INFOPLIST_FILE = YES`, also read the `INFOPLIST_KEY_*` build
  settings.
- **Keys that matter:**
  - `NSUserTrackingUsageDescription`
  - `UIApplicationSceneManifest`
  - `CFBundleURLTypes`
  - `SKAdNetworkItems` and `NSAdvertisingAttributionReportEndpoint`
  - `FacebookAutoLogAppEventsEnabled`
- **Universal links:** `applinks:` domains in
  `com.apple.developer.associated-domains`, in the `.entitlements` file.

## Lifecycle and link entry points

- **Launch:** `application(_:didFinishLaunchingWithOptions:)`. A SwiftUI app
  uses an `@UIApplicationDelegateAdaptor` for this.
- **Return to foreground:** `applicationDidBecomeActive`, or a
  `UIApplication.didBecomeActiveNotification` observer.
- **Scenes:** with a `UIApplicationSceneManifest` (iOS 13 and later), lifecycle
  events and links go to the scene delegate, and the matching app-delegate
  callbacks don't run.
  - Foreground: `sceneDidBecomeActive`.
  - Links on a cold start: `connectionOptions.urlContexts` and
    `userActivities` in `scene(_:willConnectTo:options:)`.
  - Links on a warm start: `scene(_:continue:)` and
    `scene(_:openURLContexts:)`.
- **Without scenes:** universal links arrive in
  `application(_:continue:restorationHandler:)`, and URL schemes in
  `application(_:open:options:)`.
- **SwiftUI:** `.onOpenURL` and `.onContinueUserActivity`.

## ATT, SKAdNetwork and AEM

- **ATT (iOS 14.5 and later):**
  - The IDFA needs an authorised
    `ATTrackingManager.requestTrackingAuthorization`.
  - The prompt shows only while the app is active. A request from the launch
    methods, before the app is active, isn't shown.
  - Only a reachable, app-owned request call counts as the prompt.
  - `NSUserTrackingUsageDescription` is required when the app requests ATT.
- **Meta's SKAdNetwork IDs:** `v9wttpbfk9.skadnetwork` and
  `n38lu8286q.skadnetwork`, under `SKAdNetworkItems`.
  - They're needed only when the app shows Meta Audience Network ads:
    `import FBAudienceNetwork` with an ad load, or a Meta mediation adapter.
  - An app that only advertises on Meta needs none of these.
- **App AEM:** Meta appends `campaign_ids` to the ad's deep link. The MMP SDK
  reads them when the app forwards the link.
- **Facebook SDK and AEM:**
  - AEM Auto Setup arrived in the Facebook SDK for iOS 16.0.0
    (`FBSDKCoreKit`, `FacebookCore`, or the `facebook-ios-sdk` package). A
    resolved version below 16.0.0 fails `aem-auto-setup`.
  - With an unresolved version, or no Facebook SDK, keep App AEM in the
    checklist.
  - Advertiser Tracking Enabled is a Facebook SDK setting.

## StoreKit

- **StoreKit 1:** `paymentQueue(_:updatedTransactions:)`. Only `.purchased` is
  a new completed payment. `.restored` and `.deferred` are not.
- **StoreKit 2:**
  - `product.purchase()` returns `.success` with a `.verified` or
    `.unverified` result, `.pending`, or `.userCancelled`.
  - `Transaction.updates` delivers transactions completed elsewhere.
  - `Transaction.currentEntitlements` and `Transaction.all` replay old
    transactions.
  - Sending an `.unverified` transaction, or one read through
    `unsafePayloadValue`, fails `completed-only`.
- **Prices:**
  - `SKProduct.price` is an `NSDecimalNumber`, with the code in
    `priceLocale.currencyCode`.
  - `Product.price` is a `Decimal`, with the code in
    `priceFormatStyle.currencyCode`.
  - `displayPrice`, `localizedPrice` and `currencySymbol` are display strings.
- **Transaction IDs:** `transactionIdentifier` (StoreKit 1), and `id` or
  `originalID` (StoreKit 2). The product ID doesn't identify a transaction.

## Ad SDKs

- **AdMob:** `paidEventHandler` gives `GADAdValue.value` in currency units
  (there are no micros on iOS), and `currencyCode`.
- **AppLovin MAX:** `didPayRevenue(for:)` gives `ad.revenue` in currency units,
  and `-1` on error (`ad-value-valid`).
- **Audience Network shown directly:** `FBAdView`, `FBInterstitialAd`,
  `FBRewardedVideoAd` or `FBNativeAd`, with no mediation, has no per-impression
  callback (`audience-network-direct`).

## Facebook SDK

- Automatic purchase logging is controlled by `FacebookAutoLogAppEventsEnabled`
  in Info.plist, or the App Dashboard toggle.
- An explicit `AppEvents.shared.logPurchase` or `fb_mobile_purchase` on the
  same payment is a second path (`one-purchase-path`).

## Sources

- [ATT](https://developer.apple.com/documentation/apptrackingtransparency)
- [Scenes](https://developer.apple.com/documentation/uikit/app_and_environment/scenes)
- [StoreKit 2 transactions](https://developer.apple.com/documentation/storekit/transaction)
- [Meta SKAdNetwork](https://developers.facebook.com/docs/SKAdNetwork)
- [Meta AEM for apps](https://developers.facebook.com/docs/app-events/guides/aggregated-event-measurement)
- [AdMob paid events](https://developers.google.com/admob/ios/impression-level-ad-revenue)
