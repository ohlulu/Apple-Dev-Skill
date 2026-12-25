# UIButton.Configuration

A button with a `configuration` ignores `titleLabel?.font` and `contentEdgeInsets`, whether they are set before or after it. The title renders at the default ~17pt with the configuration's insets, with no warning. `setTitle`, `setTitleColor`, and `setImage` still work, which hides the problem (iOS 26.5, 27.2).

```swift
var config = UIButton.Configuration.plain()
config.title = text
config.baseForegroundColor = theme.textPrimary
config.contentInsets = NSDirectionalEdgeInsets(top: 4, leading: 6, bottom: 4, trailing: 6)
config.titleTextAttributesTransformer = UIConfigurationTextAttributesTransformer { incoming in
    var attributes = incoming
    attributes.font = .systemFont(ofSize: 13, weight: .semibold)
    return attributes
}
button.configuration = config
```

- When the font depends on state, build a fresh configuration for each state. Patching the old one leaves the previous transformer active.
- `.system` buttons and configurations draw an SF Symbol larger than its own `SymbolConfiguration` (a 9pt symbol: 16.7×13 instead of 13×10). `.custom` keeps the natural size, which matters for small icon badges.
