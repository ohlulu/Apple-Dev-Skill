# Keyboard Avoidance

| Content | Mechanism |
|---|---|
| Input bar, button, or form pinned to the bottom | constrain to `view.keyboardLayoutGuide.topAnchor`. It ignores a floating keyboard unless `followsUndockedKeyboard = true` |
| Scroll view | the inset handler below |

A custom `inputView` counts as a keyboard and needs nothing extra.

## Inset Handler for Scroll Views

Keep one instance per screen in a property.

```swift
@MainActor
final class KeyboardScrollHandler: NSObject {
    private weak var scrollView: UIScrollView?
    private var baselineContentInset: UIEdgeInsets = .zero
    private var baselineIndicatorInset: UIEdgeInsets = .zero
    private var currentOverlap: CGFloat = 0

    init(scrollView: UIScrollView) {
        self.scrollView = scrollView
        super.init()
        captureBaseline()
        // Selector observers end with this object. Block observers would need their tokens removed.
        let nc = NotificationCenter.default
        nc.addObserver(self, selector: #selector(keyboardWillChange),
                       name: UIResponder.keyboardWillChangeFrameNotification, object: nil)
        nc.addObserver(self, selector: #selector(keyboardDidChange),
                       name: UIResponder.keyboardDidChangeFrameNotification, object: nil)
    }

    @objc private func keyboardWillChange(_ note: Notification) { handle(note, settled: false) }
    @objc private func keyboardDidChange(_ note: Notification) { handle(note, settled: true) }

    private func captureBaseline() {
        guard let scrollView else { return }
        baselineContentInset = scrollView.contentInset
        baselineIndicatorInset = scrollView.verticalScrollIndicatorInsets
    }

    private func handle(_ note: Notification, settled: Bool) {
        guard let scrollView, let screen = scrollView.window?.screen,
              let endFrame = note.userInfo?[UIResponder.keyboardFrameEndUserInfoKey] as? CGRect,
              let duration = note.userInfo?[UIResponder.keyboardAnimationDurationUserInfoKey] as? TimeInterval,
              let curve = note.userInfo?[UIResponder.keyboardAnimationCurveUserInfoKey] as? UInt
        else { return }

        // The frame is in screen coordinates; from: nil would mean the window's.
        let converted = scrollView.convert(endFrame, from: screen.coordinateSpace)
        let overlap = Self.bottomOverlap(keyboardFrame: converted, in: scrollView.bounds)

        // The settled pass only acts when the host view moved under the keyboard.
        if settled, abs(overlap - currentOverlap) <= 0.5 { return }
        currentOverlap = overlap

        var options = UIView.AnimationOptions(rawValue: curve << 16)
        options.formUnion(.beginFromCurrentState)

        UIView.animate(withDuration: duration, delay: 0, options: options) {
            var content = self.baselineContentInset
            content.bottom = max(self.baselineContentInset.bottom, overlap)
            scrollView.contentInset = content

            var indicator = self.baselineIndicatorInset
            indicator.bottom = max(self.baselineIndicatorInset.bottom, overlap)
            scrollView.verticalScrollIndicatorInsets = indicator
        }

        // Scroll active field into view
        if overlap > 0, let responder = scrollView.findFirstResponder() {
            let rect = responder.convert(responder.bounds, to: scrollView)
            scrollView.scrollRectToVisible(rect.insetBy(dx: 0, dy: -16), animated: true)
        }
    }

    static func bottomOverlap(keyboardFrame: CGRect, in scrollBounds: CGRect) -> CGFloat {
        let intersection = scrollBounds.intersection(keyboardFrame)
        guard !intersection.isNull, !intersection.isEmpty else { return 0 }
        guard intersection.maxY >= scrollBounds.maxY - 0.5 else { return 0 }
        return scrollBounds.maxY - intersection.minY
    }
}
```

- **Measure twice.** An iPad form sheet moves inside the same keyboard animation, so `keyboardWillChangeFrame` measures against its old position (212pt computed, 39pt real). `keyboardDidChangeFrame` corrects it.
- **Overlap is an intersection.** `bounds.maxY - keyboard.minY` reports a phantom inset for a floating keyboard parked beside the sheet. Count an intersection only when it reaches the scroll view's bottom edge.
- Keep the baseline inset; it may already account for a tab bar.

## Tap Outside to Dismiss Must Ignore Controls

A root-view tap recognizer that calls `endEditing(true)` needs `cancelsTouchesInView = false` **and** must refuse touches on controls:

```swift
func gestureRecognizer(_: UIGestureRecognizer, shouldReceive touch: UITouch) -> Bool {
  var candidate = touch.view
  while let current = candidate {
    if current is UIControl { return false }
    candidate = current.superview
  }
  return true
}
```

The recognizer fires before `touchesEnded` reaches the button. `endEditing` starts a keyboard-hide layout pass that moves the button's model frame at once, so the touch-up tests as outside and the action never runs. The user sees the keyboard drop and has to tap again. `cancelsTouchesInView = false` does not prevent this, and deferring `endEditing` only hides it.

A control tap therefore no longer dismisses the keyboard. A control that needs that calls `endEditing` itself.
