# Self-Sizing

Measuring one view's natural size, and sizing a sheet or popover from it. Steps of different heights in one card → [step-transition-sizing](step-transition-sizing.md); tooltip bubbles → [popover-tooltip](popover-tooltip.md).

Ask Auto Layout for a height instead of summing constants:

```swift
let size = contentStack.systemLayoutSizeFitting(
    CGSize(width: targetWidth, height: UIView.layoutFittingCompressedSize.height),
    withHorizontalFittingPriority: .required,
    verticalFittingPriority: .fittingSizeLevel
)
```

A result near zero means the vertical constraint chain has a gap, or the content sits in a `UIScrollView`, which has no preferred height.

## A View Reports Its Size; Its Parent Places It

A reusable view never writes its own `frame`, `center`, or `bounds.size`, and never constrains itself to its superview (for example from `didMoveToSuperview`). It reports a size and lays out children against `bounds`. Otherwise it fights the parent's next layout pass, and the result depends on which ran last. The other half of the rule → [shadow-and-clipping](shadow-and-clipping.md) → "Each View Sizes Its Own Layers".

## `preferredContentSize` for Sheets and Popovers

Set it at the end of `viewDidLoad`, after constraints and data are in place, and again whenever the content changes.

- **Inside a `UINavigationController`, the sheet follows the navigation controller's size, not the root's.** The navigation controller tracks its root only upward after the first change, so a shrinking root leaves a gap under the content. Write the root's value onto the navigation controller on every change, for example from `override var preferredContentSize { didSet { … } }` on the root. It reads back with the bar height added; write the root's value as is. Measured on iOS 18.6 and 26.5.
- **The resize may not animate.** On iOS 26.5 an iPad form sheet snaps to the new size.
- **If you re-measure on every layout pass, read the live width.** Using the width stored at init reverts any caller that changed `preferredContentSize.width`: the sheet reaches the new width and then snaps back.

```swift
override func viewDidLayoutSubviews() {
  super.viewDidLayoutSubviews()
  let width = preferredContentSize.width          // not the init parameter
  preferredContentSize = CGSize(width: width, height: measuredHeight(for: width))
}
```
