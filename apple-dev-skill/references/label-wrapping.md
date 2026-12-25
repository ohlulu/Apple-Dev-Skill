# Multiline Labels in Stack Views

For a `numberOfLines = 0` label that truncates or pushes a neighbour out. Detecting whether it wrapped → [overflow-detection](overflow-detection.md).

## The Icon Beside the Label Vanishes

In a horizontal `[icon, wrapping label]` row, set both priorities on the icon:

```swift
icon.setContentHuggingPriority(.required, for: .horizontal)
icon.setContentCompressionResistancePriority(.required, for: .horizontal)
```

Hugging does nothing against compression. The label and the icon tie at 750, and the engine may crush the icon to zero width instead of wrapping the text. It looks random: some rows lose their icon while identical ones keep it.

## The Label Shows "…" Although `numberOfLines == 0`

A label measured on one line while its container was wide can keep that height when a later pass narrows it (split-view panes, preferred-width columns, rebuilt rows). Let the label sync itself:

```swift
final class WrappingLabel: UILabel {
  override func layoutSubviews() {
    super.layoutSubviews()
    if preferredMaxLayoutWidth != bounds.width { preferredMaxLayoutWidth = bounds.width }
  }
}
```

The sync must live in the label. An ancestor's `layoutSubviews` runs before deep labels get their final bounds and may not run again.
