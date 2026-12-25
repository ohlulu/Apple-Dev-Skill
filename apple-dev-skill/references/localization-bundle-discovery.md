# Settings Shows No Language Picker

iOS decides whether to show Settings → Apps → [App] → Preferred Language from the **main bundle** only: `CFBundleLocalizations` in Info.plist, or `*.lproj` folders at the root of the `.app`. An app that keeps all strings in a resources framework has neither, so it counts as single-language even though its translations work.

Declare the languages in the **app** target's Info.plist:

```swift
infoPlist: .extendingDefault(with: [
    "CFBundleLocalizations": ["en", "zh-Hant"],       // exactly the .lproj folder names
    "CFBundleAllowMixedLocalizations": true,          // strings live in another bundle
])
```

- Check the product with `plutil -p App.app/Info.plist`, then **delete and reinstall** the app; Settings caches the list at install time.
- `CFBundleDevelopmentRegion` is only the fallback language. Leave it alone.
- The picker appears but changes nothing: the code reads strings from `Bundle.main` instead of the framework's bundle (`Bundle.module`).
- Strings are missing only inside an extension → [app-extension-targets](app-extension-targets.md) → "`Bundle.main` Is the Extension".
