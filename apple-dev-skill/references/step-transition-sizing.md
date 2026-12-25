# Step Transition Sizing (Wizard / Multi-Step Cards)

Swapping child view controllers of different heights inside one card, so that the incoming step enters at its final size.

**Not for** animating one view's height (→ [animation](animation.md)) or sizing a sheet (→ [self-sizing](self-sizing.md)).

## Why the Card Resizes Mid-Slide

While both children are pinned to the container's top and bottom, Auto Layout solves one height that compromises between them. The animation block then tweens that compromise. Three parts prevent it; drop any one and the resize returns.

### 1. One explicit container height

```swift
containerHeight = containerView.heightAnchor.constraint(equalToConstant: Self.cardMaxHeight)
containerHeight.priority = .defaultHigh   // the required caps below may still compress it
NSLayoutConstraint.activate([
  containerHeight,
  containerView.heightAnchor.constraint(lessThanOrEqualToConstant: Self.cardMaxHeight),
  containerView.bottomAnchor.constraint(lessThanOrEqualTo: view.safeAreaLayoutGuide.bottomAnchor, constant: -24),
  containerView.bottomAnchor.constraint(lessThanOrEqualTo: view.keyboardLayoutGuide.topAnchor, constant: -16),
])
```

### 2. Measure the incoming child

```swift
func preferredCardHeight(for vc: UIViewController) -> CGFloat {
  vc.loadViewIfNeeded()
  let fitting = vc.view.systemLayoutSizeFitting(
    CGSize(width: Self.cardWidth, height: 0),
    withHorizontalFittingPriority: .required,
    verticalFittingPriority: .fittingSizeLevel
  )
  return min(max(fitting.height, minClamp), Self.cardMaxHeight)
}
```

A child that wraps its content in a `UIScrollView` measures near zero, because a scroll view has no preferred height. Give it one inside the child:

```swift
let hug = scrollView.contentLayoutGuide.heightAnchor.constraint(equalTo: scrollView.frameLayoutGuide.heightAnchor)
hug.priority = .defaultLow
hug.isActive = true
```

### 3. Replace the outgoing child with a snapshot

```swift
centerX.constant = slideDistance * direction   // new child parked off screen
containerView.layoutIfNeeded()

let snapshot = oldVC.view.snapshotView(afterScreenUpdates: true) ?? UIView()
snapshot.frame = view.convert(oldVC.view.bounds, from: oldVC.view)
oldVC.willMove(toParent: nil)
oldVC.view.removeFromSuperview()
oldVC.removeFromParent()
view.insertSubview(snapshot, aboveSubview: containerView)   // in `view`: inside the container it would resize too

containerHeight.constant = newPreferredHeight
view.layoutIfNeeded()                                       // settle the height BEFORE animating

UIView.animate(withDuration: 0.3, delay: 0, options: .curveLinear) {
  centerX.constant = 0
  snapshot.transform = CGAffineTransform(translationX: -slideDistance * direction, y: 0)
  snapshot.alpha = 0
  self.containerView.layoutIfNeeded()
} completion: { _ in
  snapshot.removeFromSuperview()   // otherwise an invisible view blocks taps
  newVC.didMove(toParent: self)
}
```
