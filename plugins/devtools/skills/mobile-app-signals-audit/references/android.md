# Android

Platform facts for native Android apps. SDK-specific names are in the MMP file.

## Project and app target

- **Native Android project:** `settings.gradle(.kts)` and at least one app
  module.
  - An app module applies the Android application plugin, either directly, by a
    version-catalog alias, or through a convention plugin.
  - Library modules the app depends on are part of the app.
  - `com.android.test` modules are not app targets.
  - A module named as a sample, demo or example app, such as `:sample` or
    `:demo`, is not an app target.
- **Cross-platform apps:** Unity (`unityLibrary`, or `Assets/` with
  `ProjectSettings/`), Flutter (`pubspec.yaml`) and React Native
  (`react-native` in `package.json`).
  - When the app's native Android code calls the MMP SDK directly, audit that
    code with the MMP file.
  - When the MMP is called only from C#, Dart or JavaScript, run a generic
    audit (`generic.md`).
- **Launch entry point:** `onCreate` of the `Application` class named by
  `android:name` in the manifest.
- **Language:** `kotlin`, `java` or `kotlin-java`, from the app-owned files that
  call the SDK.
- **Not evidence:** `build/`, `.gradle/`, generated sources, test source sets
  (`src/test/`, `src/androidTest/`), the `src/debug/` source set and other
  debug-only variants, and vendored SDK source.
- **Code behind `if (BuildConfig.DEBUG)`** doesn't ship in release.

## Dependencies

- **Where a version can come from:**
  - a literal version;
  - any version catalog registered in `settings.gradle(.kts)`, not only
    `gradle/libs.versions.toml`;
  - a BOM;
  - a variable in `gradle.properties` or a build file;
  - a local `.aar`.
- **Catalog accessors:** `deps.foo.bar` is the alias `foo-bar` in the catalog
  named `deps`.
- **Lockfiles win.** Prefer a lockfile or resolved dependency report over the
  version a build file requests. Record both if they differ.
- **Unresolved versions:** a dynamic version (`6.+`) or an unresolved variable
  means `version_state=unresolved`.
- **Which dependencies ship:**
  - Ships: `implementation`, `api`, `runtimeOnly`, and their build-type or
    flavor variants.
  - Doesn't ship: `debugImplementation`, `testImplementation`, `compileOnly`.
- **Libraries that matter for Meta:**
  - `com.android.installreferrer:installreferrer`: the Google Play Install
    Referrer;
  - `com.google.android.gms:play-services-ads-identifier`: the advertising ID;
  - `com.android.billingclient:billing`: Google Play Billing.

## Manifest

- **Judge the merged release manifest:** the app's manifest plus those of its
  libraries and SDKs. `tools:node="remove"` strips a merged element, such as the
  `AD_ID` permission.
- **Link entry points:** activities with `VIEW` intent filters, for custom
  schemes or App Links.
  - An activity with a non-`standard` launch mode is reused. It gets warm-start
    links in `onNewIntent`.

## Google Play Billing

- `priceAmountMicros` is the price × 1,000,000. Divide it by `1_000_000.0`.
- `formattedPrice` is a display string. `priceCurrencyCode` is the ISO code.
- `onPurchasesUpdated` also delivers `PENDING` purchases. Only `PURCHASED` is a
  completed payment.
- The order ID or purchase token identifies a transaction. The product ID
  doesn't.

## Ad SDKs

- **AdMob:** `setOnPaidEventListener` gives `adValue.valueMicros`, which is in
  micros (divide by 1,000,000), and `currencyCode`.
- **AppLovin MAX:** `onAdRevenuePaid` gives `ad.revenue` in currency units, and
  `-1` on error (`ad-value-valid`).
- **Audience Network shown directly:** `com.facebook.ads` `AdView`,
  `InterstitialAd`, `RewardedVideoAd` or `NativeAd`, with no mediation, has no
  per-impression callback (`audience-network-direct`).

## Facebook SDK

- It logs Play purchases automatically by default. That's controlled by
  `com.facebook.sdk.AutoLogAppEventsEnabled`,
  `FacebookSdk.setAutoLogAppEventsEnabled`, or the App Dashboard toggle.
- An explicit `AppEventsLogger.logPurchase` or `fb_mobile_purchase` on the same
  payment is a second path (`one-purchase-path`).

## Sources

- [Merged manifest](https://developer.android.com/build/manage-manifests)
- [Play Install Referrer](https://developer.android.com/google/play/installreferrer/library)
- [Advertising ID and the `AD_ID` permission](https://support.google.com/googleplay/android-developer/answer/6048248)
- [Play Billing](https://developer.android.com/google/play/billing/integrate)
- [AdMob paid events](https://developers.google.com/admob/android/impression-level-ad-revenue)
- [Facebook SDK automatic events](https://developers.facebook.com/docs/app-events/getting-started-app-events-android)
