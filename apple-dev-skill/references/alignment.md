# Aligning Text of Different Sizes

Use `firstBaselineAnchor` when mixed sizes should read as one line of prose, and `centerYAnchor` for icon plus text.

**Baseline anchors need Auto Layout all the way down.** In a container that positions children in `layoutSubviews`, child frames are still zero when the constraint resolves, so the reported baseline is wrong and the label shifts. `UIStackView` is fine; for a manual-frame container, use centerY.

**Measure control heights; do not add them up.** Offsets such as `icon.top + 6`, which assume a 24pt pill, drift with fonts and configuration padding. Measure a real instance once:

```swift
static let measuredHeight: CGFloat =
    makePillButton(title: "X").systemLayoutSizeFitting(UIView.layoutFittingCompressedSize).height

pillFlow.topAnchor.constraint(equalTo: iconView.centerYAnchor, constant: -PillButton.measuredHeight / 2)
```

A cached value is stale after a Dynamic Type change; recompute it when the content size category changes.
