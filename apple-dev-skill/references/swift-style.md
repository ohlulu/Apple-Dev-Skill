# Swift Coding Style

Conventions and traps for app code. Ordinary Swift practice is assumed.

## Types

- **Memberwise init trap**: a struct's `let` with a default value is excluded from the synthesized init, so callers cannot override it. Use `var` with a default.
- **Contradicting fields mean the model is wrong.** Replace a boolean plus an optional with an enum with associated values.
- **Untyped `throws` by default.** `throws(E)` becomes a source break as soon as a new failure appears; reserve it for module-internal code and generic pass-through.
- **Nest errors in the concrete type** (`FileImageStorage.Error`). Protocols declare plain `throws`.

### Appearance Variants Are Configuration, Not an `enum Style`

An `enum Style` whose cases differ only in colors, fonts, or spacing scatters each variant across `style == .x ? a : b` branches. Choose by how widely the look is reused, not by how many values differ:

- **Reused widely, or named by the design system**: a `struct` of the varying values with named `static` presets, like `UIButton.Configuration.filled()`. Use the design system's name, never the screen's. A variant is a preset plus its changes.
- **Local to one or two call sites**: expose only the subviews that vary, keep the rest private, and let each call site set them in its factory method.
- **Layout or data differ** (`.top(inset:)` vs `.center`): keep the enum.

```swift
final class RankEntryView: UIView {
    let nicknameLabel = UILabel()           // exposed: varies per call site
    private let avatarView = UIImageView()  // identical everywhere
}

private func makeEntryView() -> RankEntryView {
    let view = RankEntryView()
    view.nicknameLabel.textColor = .secondaryLabel
    return view
}
```

An existing `enum Style` counts as a project convention only when a written style guide prescribes it.

## Files

- Private members go in an extension at the end of the file. A very small file may keep them in the type.
- MARK: UIKit subclasses use the anchors in [file-structure](file-structure.md). Plain types skip MARK inside the body and mark an extension only when its purpose is not obvious.

## Load-Bearing Lines

A line whose removal compiles and passes the tests but breaks at runtime carries a comment that says what breaks:

```swift
// Load-bearing: forces the view to load so the transition queue can drain;
// without it, off-screen instances never report ready.
_ = self.view
```

Never delete such a line as redundant without reproducing that failure first.
