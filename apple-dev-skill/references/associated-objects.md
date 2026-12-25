# Replacing `objc_setAssociatedObject`

Every common UIKit use has a type-safe replacement. Avoid `OBJC_ASSOCIATION_ASSIGN` in particular: it is `unsafe_unretained`, so it dangles instead of becoming nil.

| It was used to | Use instead |
|---|---|
| retain a `UIControl` event handler | `addAction(UIAction { … }, for:)`; the control retains it |
| retain a delegate or data source (`UIPickerView`, `UITextView`) | a stored property on a subclass of the view that uses it |
| retain a gesture recognizer's target | a view subclass that is its own target |
| attach data to a view you cannot subclass | a wrapper view with a stored property |
| keep a session object alive during an async flow (OAuth) | a class instance held in a local variable by the awaiting caller, not a static property |

## Traps the Replacements Introduce

- **A subclass that sets `self.delegate = self` loses it silently** when a caller assigns its own delegate. Use `addTarget` for the subclass's own reactions and leave `delegate` to callers.
- **Wrapping changes view identity.** `stackView.arrangedSubviews` now holds the wrapper, so every `view is ConcreteType`, `as?` cast, and `arrangedSubviews.first(where:)` stops matching. Update all of them in the same change.
