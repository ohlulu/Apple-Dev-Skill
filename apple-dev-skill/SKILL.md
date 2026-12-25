---
name: apple-dev-skill
description: >-
  Use when working in any iOS / iPadOS / macOS app project — load
  before reading or changing app code, UI, or build settings when
  cwd is an Xcode/Tuist project or has .swift files in an app
  target. Load even when the prompt is plain-language design / UX
  talk ("this page", "the push feels wrong", "background should be
  grey") not naming Apple APIs — the task decides, not phrasing.
  NOT for server-side Swift, Linux Swift, CLI tools, or
  platform-agnostic SPM libs.
  Trigger words: UIKit, UIViewController, UISplitViewController,
  UIViewRepresentable, SwiftUI bridging, Xcode, xcconfig, Tuist,
  SPM, Makefile, Project.swift, build phase, feature module,
  app extension, widget, XCUITest, localization, push, transition,
  sheet, popover, tab bar, navigation, keyboard, gesture, animation,
  layout, 畫面, 按鈕, 切換, 返回, 底色, 佈局, 動畫, 導航, 工具列,
  彈窗, 鍵盤, 手勢, 專案設定, 建置設定, 模組化, 在地化.
---

# Apple Dev Skill

Traps, measured platform behavior, and project conventions for Apple app development.

## Precedence

User instructions win, then the project's established conventions, then this skill's defaults. Ask when local conventions conflict with each other. When a convention is a correctness or safety bug, raise it: neither copy it nor silently fix it.

## Visual Bugs: Find the Cause, Don't Stack Suppressions

If a fix reveals a new symptom, or you are about to add a second suppression (`performWithoutAnimation`, `setDisableActions`, `removeAllAnimations`, a hidden-by-default flag), the first one was a workaround. Stop and run the ladder in [implicit-animations](references/implicit-animations.md) → "Symptom Stacking".

After one failed fix, load the `systematic-debugging` skill. After a second, search the web for the exact API name and symptom before trying again.

## UI Changes Are Done on Screenshot Evidence

1. If the project has a Makefile, build, test, and run through its targets; a hand-typed `xcodebuild` or `simctl` uses another DerivedData and skips the result checks.
2. Build, run, and capture a simulator screenshot (`sim-use` / `simctl`); downscale before reading (`sips --resampleWidth 640 <file>`).
3. Compare it with the intent. With a mockup, read both and list every visible difference: spacing, typography, color, alignment, shadows, missing elements.
4. Fix and re-capture until the list is empty or each remaining item has a stated platform reason.

## Topic Router

Read every matching reference before editing. "→" names the file that owns a neighbouring case.

### Lists and Images

| Read when | Reference |
|-----------|-----------|
| Building a list with heterogeneous cells, row/section controllers, or load-more; a sticky header shows content above it; rows animate on first load | [list-composition](references/list-composition.md) |
| Using a diffable data source: choosing identifiers, `reconfigureItems`, stuck half-hidden views, a tapped row that flashes, focus halo. Cell registration in any collection view | [diffable-data-source](references/diffable-data-source.md) |
| Loading remote or disk images in reused cells: cancellation, cache key, flicker. Resize API → image-resizing | [cell-image-loading](references/cell-image-loading.md) |
| Resizing an image for display, upload, or from a large file | [image-resizing](references/image-resizing.md) |
| A `UIImageView` subclass driving its own frames, or many animated images on screen; frames arrive but the screen is frozen | [animated-image-playback](references/animated-image-playback.md) |
| Picking photos | [photo-picker](references/photo-picker.md) |

### Motion

| Read when | Reference |
|-----------|-----------|
| Writing an animation: default durations and curves, expand/collapse, staggered entrance, custom-layout height | [animation](references/animation.md) |
| Something moves with no `animate {}` you wrote, or content grows from the top-left corner on appearance | [implicit-animations](references/implicit-animations.md) |
| Inserting or removing a row inside one settings-style card cell | [compound-cell-row-animation](references/compound-cell-row-animation.md) |
| Swapping steps of different heights inside one card (wizard) | [step-transition-sizing](references/step-transition-sizing.md) |
| Tap-to-enlarge image viewer: hero, pinch zoom, pan to dismiss | [zoomable-image-preview](references/zoomable-image-preview.md) |
| A card growing into a detail with *different* content (read zoomable-image-preview first) | [card-zoom-transition](references/card-zoom-transition.md) |

### Layout and Controls

| Read when | Reference |
|-----------|-----------|
| Measuring a view's height; sizing a sheet, popover, or self-sizing cell | [self-sizing](references/self-sizing.md) |
| Checking whether content wrapped or overflowed | [overflow-detection](references/overflow-detection.md) |
| A `numberOfLines = 0` label truncates, or an icon beside it vanishes | [label-wrapping](references/label-wrapping.md) |
| Aligning text of different sizes, especially in manual-frame containers | [alignment](references/alignment.md) |
| A shadow, corner radius, border, or gradient layer renders wrong; color seam in a sheet | [shadow-and-clipping](references/shadow-and-clipping.md) |
| Keyboard covers content; tap-to-dismiss swallows button taps | [keyboard-avoidance](references/keyboard-avoidance.md) |
| `UIButton.Configuration` ignores a font or inset; a small button icon renders too large | [uibutton-configuration](references/uibutton-configuration.md) |
| Small info popover with an arrow; menu or popover for a choice | [popover-tooltip](references/popover-tooltip.md) |

### Navigation, OS Versions, Devices

| Read when | Reference |
|-----------|-----------|
| Large title disappears or stays collapsed, bar background, search field tint | [navigation-bar-appearance](references/navigation-bar-appearance.md) |
| `UISplitViewController` / iPad master-detail | [split-view-controller](references/split-view-controller.md) |
| A centre action button (`+`) in the tab bar | [tab-bar-action-button](references/tab-bar-action-button.md) |
| Suspected iOS 26 regression | [ios-26-behavior-changes](references/ios-26-behavior-changes.md) |
| Moving an app or its tests to iOS 27; Vision OCR got worse | [ios-27-behavior-changes](references/ios-27-behavior-changes.md) |
| iPhone Duo poses, bars, sheets | [iphone-duo](references/iphone-duo.md) |
| SwiftUI breaks on rotation, resize, fold, or large text | [size-change-traps](references/size-change-traps.md) |

### Code Structure and Testing

| Read when | Reference |
|-----------|-----------|
| Creating a UIKit subclass file: member order, extensions, layout section | [file-structure](references/file-structure.md) |
| Writing Swift types: memberwise init trap, appearance variants, error placement, MARK, load-bearing comments | [swift-style](references/swift-style.md) |
| Wiring a screen: composer, navigation closures, bootstrap on recreated controllers | [composer](references/composer.md) |
| About to use `objc_setAssociatedObject`, or wrapping arranged subviews | [associated-objects](references/associated-objects.md) |
| `UIViewRepresentable` | [uiview-representable](references/uiview-representable.md) |
| Testing UIKit screens; making an app XCUITest-ready; test bundle aborts | [testing](references/testing.md) |

### Localization and Cloud

| Read when | Reference |
|-----------|-----------|
| Adding a language; Settings shows no language picker | [localization-bundle-discovery](references/localization-bundle-discovery.md) |
| Styling part of a localized string, plurals, `.strings` escapes | [localized-formatting](references/localized-formatting.md) |
| iCloud Documents: discovery, download, upload, Files visibility | [icloud-ubiquity](references/icloud-ubiquity.md) |
| Any cloud backup/restore feature; Google Drive or Dropbox REST | [cloud-backup-providers](references/cloud-backup-providers.md) |

### Xcode, Build, Release

| Read when | Reference |
|-----------|-----------|
| Setting up a project or workspace, synced folders, schemes, debug icon/name; `print` or `Logger` output is missing | [xcode-project-setup](references/xcode-project-setup.md) |
| Splitting into modules, placing new code, static vs dynamic linkage | [modular-architecture](references/modular-architecture.md) |
| Adding an app extension, moving code into a module one links, or code fails only inside one | [app-extension-targets](references/app-extension-targets.md) |
| Editing build settings; Swift version not taking effect under Tuist; Xcode upgrade | [xcconfig](references/xcconfig.md) |
| Formatter, linter, or Crashlytics dSYM scripts | [build-phases](references/build-phases.md) |
| Adding SPM packages in a Tuist project | [tuist-spm-integration](references/tuist-spm-integration.md) |
| Judging whether an `xcodebuild` build or test run passed; Keychain `-34018` on the simulator | [xcodebuild-error-detection](references/xcodebuild-error-detection.md) |
| Writing or changing a Makefile; the CLI shows fewer warnings than Xcode. Start from [Makefile.template](references/Makefile.template), [device-udid.sh](references/device-udid.sh), [xcode-close.applescript](references/xcode-close.applescript) | [makefile](references/makefile.md) |
| Scripting archive, export, or TestFlight upload; `exportArchive` signing fails | [cli-distribution-signing](references/cli-distribution-signing.md) |
