# Xcode Project Setup

Workspace layout and project-level conventions, with Tuist as the default generator. When to split into modules → [modular-architecture](modular-architecture.md). Build settings → [xcconfig](xcconfig.md).

## Layout

```
Root/
├── Workspace.swift
├── Makefile
├── App/                     ← composition root
│   ├── Project.swift
│   ├── Configs/             ← xcconfig files
│   ├── Sources/  Tests/  Resources/
└── CoreKit/                 ← one project per module
    ├── Project.swift
    ├── Configs/
    ├── Sources/CoreKit/  Sources/CoreKitiOS/
    └── Tests/CoreKitTests/
```

- Set `lastXcodeUpgradeCheck` in the workspace's `generationOptions`, or Xcode offers "recommended settings" on every open.
- With a generator, gitignore `*.xcodeproj`, `*.xcworkspace`, and `Derived/`. Without one, they are the source of truth and must be committed.

## Synced Folders

`buildableFolders: [.folder("Sources")]` creates a folder that Xcode reads from disk, so new files need no regeneration. It picks up Swift files, asset catalogs, and `.lproj` strings (Tuist 4.215). Give each target its own folder.

## Dependencies

Declare a package in the project that imports it ([tuist-spm-integration](tuist-spm-integration.md)). Reference another project's target by path: `.project(target: "CoreKit", path: "../CoreKit")`.

## Different Name and Icon for Debug

Name: define `BUNDLE_DISPLAY_NAME` per configuration in xcconfig and set `CFBundleDisplayName` to `$(BUNDLE_DISPLAY_NAME)`.

Icon: add an `AppIcon-Debug` set, and select it in the **target's inline settings**, not in xcconfig. Tuist writes `ASSETCATALOG_COMPILER_APPICON_NAME` inline, which wins over xcconfig:

```swift
.debug(name: "Debug",
       settings: ["ASSETCATALOG_COMPILER_APPICON_NAME": "AppIcon-Debug"],
       xcconfig: "Configs/AppName-Debug.xcconfig")
```

Icon files are full-bleed squares. Image tools like to add rounded corners; iOS applies its own mask.

## Shared Schemes

Declare schemes in the manifest. Tuist rewrites its schemes on every generate, so a StoreKit configuration, environment variable, or launch argument set in Xcode is lost. Without a generator, mark the scheme Shared; otherwise it stays in `xcuserdata/`.

## Traps

| Trap | Do |
|---|---|
| `print()` does not reach `log stream` or Console | use `Logger`; for `print()` from a CLI launch, see [makefile](makefile.md) → "Run" |
| `Logger` output reads `<private>` only outside the debugger | mark `.public` only what is not personal data; use `.private(mask: .hash)` to correlate the rest. Numbers and Bools are visible by default, so mark a numeric account ID `.private` |
| `git commit -- <files>` with a hook that runs `git add` leaves phantom staged and unstaged diffs | `git add`, then a plain `git commit` |
| Hardcoded bundle ID fails for Debug | read it from the built `Info.plist` |
| An analytics or crash SDK sends nothing and reports nothing | check its dashboard within a day of integrating |
