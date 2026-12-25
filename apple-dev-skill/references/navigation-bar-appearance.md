# Navigation Bar Appearance

## An Opaque Bar Hides the Large Title (iOS 26+)

On iOS 26 the bar background renders in front of the large title. With `configureWithOpaqueBackground()` or `appearance.backgroundColor`, the title shows at first, disappears after one scroll down and up, and never returns; the inline title is fine. Reproduced on 26.5 and 27.2 (FB20986869).

Only the scroll-edge state is affected, so keep that slot transparent and make the scrolled one opaque:

```swift
let edge = UINavigationBarAppearance()
edge.configureWithTransparentBackground()      // view.backgroundColor shows through

let scrolled = UINavigationBarAppearance()
scrolled.configureWithOpaqueBackground()
scrolled.backgroundColor = theme.background

for appearance in [edge, scrolled] {           // same titles in both, or they flash
  appearance.shadowColor = .clear
  appearance.titleTextAttributes = [.foregroundColor: theme.textPrimary]
  appearance.largeTitleTextAttributes = [.foregroundColor: theme.textPrimary]
}
bar.scrollEdgeAppearance = edge
bar.compactScrollEdgeAppearance = edge
bar.standardAppearance = scrolled
bar.compactAppearance = scrolled
```

If you want content to show through the bar, use the transparent appearance in every slot. Always set `scrollEdgeAppearance`: leaving it unset gives a translucent bar at the top and a flash when the user scrolls back.

## Large Title Does Not Collapse or Come Back

The navigation controller tracks one scroll view and fails without a warning.

| Symptom | Cause |
|---|---|
| Collapses but never expands again | the scroll view is pinned to `safeAreaLayoutGuide.topAnchor`. Pin it to `view.topAnchor` and keep `contentInsetAdjustmentBehavior = .automatic` |
| Never collapses | short content in a plain `UIScrollView`; set `alwaysBounceVertical = true` |
| Tracks the wrong view | another scroll view comes first in the subview order |

## Search Field

**Content shows behind the search bar strip.** The bar from `navigationItem.searchController` ignores the navigation bar's background. Give `searchBar.backgroundImage` a 1×1 opaque image in the background color. If content still shows, use `searchBarStyle = .minimal` over an opaque ancestor view.

**A tinted field turns grey on iOS 26.** `searchTextField.backgroundColor` held in a probe on 26.5 and 27.2, with and without a scope bar, but a shipping app saw it revert on a screen with a second pinned bar. Set it once and check a screenshot of the real screen. If it reverts and the screen uses the results controller, scope bar, or sidebar integration, keep `UISearchController` and accept the system tint. Otherwise do not add background images or appearance proxies on top: put a custom field in the root view above the list, and set its search accessibility trait yourself. `UIDesignRequiresCompatibility` is no way out; builds for iOS 27 ignore it.
