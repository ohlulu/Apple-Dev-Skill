# UISplitViewController on iOS 26+

## The Primary Column Floats Over the Secondary

The secondary view spans the full window, and the primary is a glass card on top of it. Content pinned to `view.leadingAnchor` starts under the card. `preferredSplitBehavior = .tile` is accepted and changes nothing.

Pin detail content to `view.safeAreaLayoutGuide.leadingAnchor` / `trailingAnchor`; the system insets it past the card. An empty placeholder hides the mistake, so check with wide content. If a card in the detail reports the full window width in `axe describe-ui`, it is pinned to `view`.

## Every Column Root Is a Navigation Controller You Built

Except for the `.compact` column, the split wraps any other root in a navigation controller of its own, including a plain host around your nav. That implicit nav:

- has an empty bar that takes 54pt of safe area, so the pane sits too low;
- does not exist yet when `setViewController(_:for:)` returns, so chrome set through `viewController(for:)?.navigationController` never applies.

Build the nav, configure its bar, then install it. For a pane with drill-down, keep one nav and replace its stack with `setViewControllers`; for sidebar rows that are peers, install a new nav per detail.

Set the secondary **before the split first appears**. With no secondary, iOS commits to a single-column layout, and setting it from the primary's `viewDidLoad` is too late.

A push inside the secondary moves views across the full window. Safe-area-pinned content stays out of the primary's region, and only the dimming and background edge are visible beside the card. Accept that; a host view controller that confines the push brings the implicit nav back.

## Detail Swap Settles In (iOS 26.0–26.4)

After `setViewController(detail, for: .secondary)`, the content grows into place: a gradient seems to crossfade, a segmented pill slides, labels expand. These are frames of one layout pass, because the view is added with a `.zero` frame and gets its real size inside the transition. `pushViewController` had the same bug until 26.2.

```swift
extension UISplitViewController {
  func setViewControllerWithoutAnimation(_ viewController: UIViewController, for column: Column) {
    UIView.performWithoutAnimation {
      setViewController(viewController, for: column)
      viewController.view.layoutIfNeeded()   // after the swap; before it, there is no real size yet
    }
  }
}
```

On 26.5 and 27.2 a plain swap already lands at its final frame, so the wrapper is needed only while the app supports 26.0–26.4.

Still moving after this, or on 26.5+? Then it is your content:

- Rows slide in below a header that is already still → [list-composition](list-composition.md) → "First-Apply Animation Gate".
- Everything grows from the corner → [implicit-animations](implicit-animations.md) → "Bind After Load".
