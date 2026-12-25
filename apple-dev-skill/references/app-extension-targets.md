# App Extension Targets

For widgets, share, notification, and intents extensions, and for code that works in the app but fails inside one.

## `APPLICATION_EXTENSION_API_ONLY`

Set it to `YES` on every extension **and every module an extension links, directly or not**. Never set it on the app or on app-only modules.

The App Store rejects extensions that use unavailable APIs such as `UIApplication.shared`; this setting turns that into a compile error. With static linkage, the module's own flag is the only check, because the linker warns only about dynamic libraries.

A Swift package cannot take the setting. Its declarations that use such an API need `@available(iOSApplicationExtension, unavailable)`.

## App-Only Capabilities in Shared Code

- **Inject it** when the extension runs the same path: pass `openURL: (URL) -> Void` and give the extension a no-op or its own version.
- **Mark it `@available(iOSApplicationExtension, unavailable)`** when only app screens call it. Every caller needs the annotation too.

## One Version for All Bundles

An extension's version and build number must equal the app's, or the upload warns with ITMS-90473. Keep both in one `Version.xcconfig` that every target includes ([xcconfig](xcconfig.md)); a copy per target drifts at the first bump.

The settings reach the product only if each Info.plist refers to them. Tuist's default plist hardcodes `1.0` and `1`, while `-showBuildSettings` shows your values (4.215). Set both keys on every target and check the built plists:

```swift
infoPlist: .extendingDefault(with: [
    "CFBundleShortVersionString": "$(MARKETING_VERSION)",
    "CFBundleVersion": "$(CURRENT_PROJECT_VERSION)",
])
```

## `Bundle.main` Is the Extension

Inside an extension, `Bundle.main` is the `.appex`, so images and strings from the app target come back nil, although the same call works in the app. Put shared resources in a module that both link, and read them through `Bundle.module` where SPM or Tuist generates it, or `Bundle(for: SomeClassInThatFramework.self)` in a hand-made framework. Do not walk up from the `.appex` path.
