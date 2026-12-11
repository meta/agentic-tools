# Generic audit

Use this file when no MMP file covers the setup:

- an MMP that has no file in `mmp/`, called through its SDK or through the
  app's own HTTP client;
- an MMP called only from a cross-platform layer: JavaScript or TypeScript in
  React Native, Dart in Flutter, or C# in Unity.

The rubric, `meta-app-events.md`, applies as written. This file takes the place
of the MMP file's SDK facts.

## Find the calls

Read the app-owned code that calls the SDK or plugin, and name each call by its
role:

- **Start:** the call that passes the SDK key or token and begins tracking.
  Note where it runs: at launch, on a screen, or after a user action or a
  consent choice.
- **Sessions:** whether the app or the SDK reports a return to the foreground.
- **Events:** the call that sends an event name and its values.
- **Revenue:** the keys that carry revenue and currency, and the ad-revenue
  call if there is one.
- **Consent:** the calls that pass the user's privacy choice to the SDK.
- **Links:** the calls that hand an incoming link, or the deferred-link result,
  to the SDK.

An MMP reached through the app's own HTTP client has the same roles: the
request that registers a session or install, and the requests that send
events.

## Plugins for AppsFlyer and Adjust

- Use `mmp/appsflyer.md` or `mmp/adjust.md` for event names, revenue keys, the
  Meta mapping and the checklist wording. They hold on every platform.
- Take the start, consent and link calls from the plugin calls in the code.
  Don't assume the plugin exposes a native setter or option.
- Native platform files, such as `mmp/appsflyer-android.md`, describe the
  native SDK. Use them only for code that calls the native SDK directly.

## Cross-platform projects

- The JavaScript, Dart or C# code that calls the plugin is app-owned code.
- The native projects still decide the facts in `android.md` and `ios.md`: the
  manifest, `AD_ID`, Info.plist and the ATT usage description. Check both
  native projects when both exist.
- Unity generates its native projects at build time. Read the editor scripts
  and plugin settings that write them, such as a post-build script that sets
  the ATT usage description.

## Write the audit

- Write recommended-event `code` with the call the app already uses. Take
  event names and keys from the MMP's shared file when there is one.
  Otherwise, write the event name as a `<placeholder>` for the dashboard to
  map.
- Don't invent API names. When you can't tell what the SDK needs, add a
  checklist item that names the SDK and the setting to check.
- Coverage:
  - `mode`: `generic`.
  - `sdk_family`: `appsflyer` or `adjust` for a plugin that wraps them,
    otherwise `other`.
  - `sdk_name`: the SDK or plugin as the project declares it, such as its
    package name, or the MMP's name and "HTTP client".
  - `platform` and `language`: those of the code that calls the SDK.
  - `version`: the plugin or SDK version that ships, or `unknown`.
  - `analysis_mode`: start with `generic audit`.
