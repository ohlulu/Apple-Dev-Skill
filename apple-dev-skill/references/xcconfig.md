# Build Settings and xcconfig

Precedence, highest first:

```
target inline  >  target xcconfig  >  project inline  >  project xcconfig
```

Put custom settings in xcconfig. Put Xcode's **recommended** settings inline in the manifest, because the "Update to recommended settings" check reads only the project file. Never set one key in both.

```
Configs/
├── Project.xcconfig              SWIFT_VERSION, concurrency, warnings
├── Version.xcconfig              MARKETING_VERSION, CURRENT_PROJECT_VERSION only
├── {Target}.xcconfig             team, isolation; #include "Version.xcconfig"
├── {Target}-Debug.xcconfig       #include "{Target}.xcconfig", then overrides
└── {Target}-Release.xcconfig
```

The app and every extension include the same `Version.xcconfig` ([app-extension-targets](app-extension-targets.md)).

## Tuist Overrides `SWIFT_VERSION`

Tuist's default settings write `SWIFT_VERSION = 5` inline on every target, so `SWIFT_VERSION = 6` in `Project.xcconfig` has no effect (Tuist 4.215). The project builds in Swift 5 mode, and strict concurrency with warnings as errors makes it look migrated.

Exclude the key on **every target**, including those without other settings; the project's own `defaultSettings` does not reach them:

```swift
let swift6Defaults: DefaultSettings = .recommended(excluding: ["SWIFT_VERSION"])

.target(name: "Foo", settings: .settings(base: [...], defaultSettings: swift6Defaults))
```

Check the resolved value, not the xcconfig text:

```bash
xcodebuild -workspace App.xcworkspace -scheme App -showBuildSettings 2>/dev/null | grep ' SWIFT_VERSION '
```

The same precedence explains any xcconfig value that seems to be ignored.

## After an Xcode Upgrade

1. Raise `lastXcodeUpgradeCheck` in `Workspace.swift`, regenerate, and open Xcode.
2. If it offers recommended settings, copy the `project.pbxproj` files aside, accept, and diff.
3. Add the new keys inline at the level where the diff shows them. The check does not follow inheritance, so some must be on the target.
4. Regenerate and confirm that the dialog is gone.
