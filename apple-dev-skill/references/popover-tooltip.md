# Popover Tooltip

A small info bubble with an arrow. For a flat list of choices, use `UIMenu` with `showsMenuAsPrimaryAction` instead.

- **Pin content to `view.safeAreaLayoutGuide`.** The arrow lies inside `view` but outside the safe area; pinning to `view` shifts the text toward the arrow.
- **Measure the label, not the view.** In `viewDidLoad` the safe area insets are not final, so `view.systemLayoutSizeFitting` returns a height with uneven padding. The system adds arrow space on top of `preferredContentSize`.

```swift
let textSize = label.sizeThatFits(CGSize(width: maxWidth - hPad * 2, height: .greatestFiniteMagnitude))
preferredContentSize = CGSize(width: min(ceil(textSize.width) + hPad * 2, maxWidth),
                              height: ceil(textSize.height) + vPad * 2)
```

- **iPhone shows a sheet by default.** Return `.none` from `adaptivePresentationStyle(for:traitCollection:)`, with the delegate set before `present`.
- Use `permittedArrowDirections = .any`; a fixed direction clips near a screen edge.
