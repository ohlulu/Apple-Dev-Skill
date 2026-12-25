# iOS 26 Behavior Changes

An index of UIKit code that was correct on iOS 18 and breaks on iOS 26. The linked file has the fix.

| Symptom | Versions | See |
|---|---|---|
| Detail content starts under the sidebar | 26.0+ | [split-view-controller](split-view-controller.md) |
| `primaryBackgroundStyle = .none` no longer removes the sidebar background | 26.0+ | set `primaryBackgroundEffect = nil` |
| New detail content grows into place after a column swap | 26.0–26.4 | [split-view-controller](split-view-controller.md) → "Detail Swap Settles In" |
| Same on `pushViewController` | 26.0–26.1 | `layoutIfNeeded()` on the pushed view after the push |
| Large title disappears after scrolling | 26.0+, 27.2 | [navigation-bar-appearance](navigation-bar-appearance.md) |
| Tinted search field turns grey | seen in one app | [navigation-bar-appearance](navigation-bar-appearance.md) → "Search Field" |
| Faint color edge where a list starts inside a sheet | 26.0+ | [shadow-and-clipping](shadow-and-clipping.md) |
| Form sheet snaps to a new `preferredContentSize` | 26.5 | [self-sizing](self-sizing.md) |

`UIDesignRequiresCompatibility = YES` in Info.plist restores the iOS 18 look for the whole app. Apple will remove it, so use it only to buy time.

**Not iOS 26 changes**, although they are often blamed on it: animated `CAGradientLayer.colors`, the sliding segmented pill, and rows fading in on the first diffable apply. See [implicit-animations](implicit-animations.md).

To confirm a regression, run the same build on an older runtime (`xcrun simctl list runtimes`; `xcodebuild -downloadPlatform iOS` to add one) before writing a workaround.
