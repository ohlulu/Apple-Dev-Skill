# Content Overflow Detection

Decide whether content wrapped by laying it out, never by estimating. `NSString.size(withAttributes:)` misses button insets and Dynamic Type, and a fixed `maxVisibleItems` is wrong on another device. Making a label wrap correctly → [label-wrapping](label-wrapping.md).

Show everything first, then measure once:

```swift
func configure(with values: [UnitValue]) {
    rebuildItems(values)                  // all visible, chevron hidden
    pendingOverflowCheck = values.count > 1
}

override func layoutSubviews() {
    super.layoutSubviews()
    guard pendingOverflowCheck, flowView.bounds.width > 100 else { return }   // early passes have no real width
    pendingOverflowCheck = false

    flowView.setNeedsLayout()
    flowView.layoutIfNeeded()
    // intrinsic height follows the content; bounds.height follows the constraints
    if flowView.intrinsicContentSize.height > ValueButton.measuredHeight + 2 {
        DispatchQueue.main.async { [weak self] in self?.onOverflowDetected?() }   // no rebuild during layout
    }
}
```

**The indicator changes the answer.** A chevron takes width, so content can fit without it and overflow with it. Give the content two trailing constraints, one to the edge and one to the chevron. Measure with the first, and activate the second only after overflow is confirmed.
