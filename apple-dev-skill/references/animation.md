# Animation Patterns

Defaults and recipes for motion you write. Motion with no `animate` block → [implicit-animations](implicit-animations.md). Rows inside one card cell → [compound-cell-row-animation](compound-cell-row-animation.md). Steps of different heights → [step-transition-sizing](step-transition-sizing.md).

## Defaults

| Motion | Duration | Curve |
|---|---|---|
| Show / hide / toggle one element | 0.1s alpha | linear |
| Transition or constraint change | by distance, ~0.25s | linear |
| Expand: height | 0.4s | spring, damping 0.85 |
| Expand: items (alpha 0→1, scale 0.85→1) | 0.3s each, 0.04s stagger | spring, damping 0.8 |
| Collapse: items, all together | 0.15s | ease-in |
| Collapse: height, after the items | 0.3s | spring, damping 0.9 |
| Entrance: cell slides in | 0.4s, 0.1s stagger | spring, damping 0.82, velocity 0.3 |
| Entrance: inner content, after the slide | 0.18s each, 0.07s stagger | ease-out |

Expand/collapse and entrance use spring without being asked. Add spring to the first two rows only on request.

## Pass a Transition Value, Not `animated: Bool`

A view that updates both with and without animation computes its end state in one function and receives *how* to apply it as a value. Branching on `animated: Bool` into two code paths lets them drift: the animated path gains a constraint the immediate path forgot.

```swift
enum LayoutTransition {
    case immediate
    case animated(duration: TimeInterval, curve: UIView.AnimationCurve)

    @MainActor func perform(_ changes: @escaping @MainActor () -> Void) {
        switch self {
        case .immediate:
            changes()
        case let .animated(duration, curve):
            let options = UIView.AnimationOptions(rawValue: UInt(curve.rawValue) << 16)
            UIView.animate(withDuration: duration, delay: 0, options: options, animations: changes)
        }
    }
}

func update(transition: LayoutTransition) {
    heightConstraint.constant = state.isExpanded ? expandedHeight : collapsedHeight
    transition.perform {
        self.badge.alpha = self.state.badgeCount > 0 ? 1 : 0
        self.layoutIfNeeded()
    }
}
```

- The first update of a new view is always `.immediate`; see [implicit-animations](implicit-animations.md) → "Views Created Mid-Update".
- An immediate update that arrives while an animated one runs (a rotation during an expand) must call `layer.removeAllAnimations()` on the views it moves, or the old animation keeps interpolating on top of the new value.

## Expand / Collapse in a Collection View Cell

Change the layout input **before** the animation block, and let the block only resolve it:

```swift
// Expand: height and item reveal run together
row.collapsibleViews.forEach {
    $0.isHidden = false
    $0.alpha = 0
    $0.transform = CGAffineTransform(scaleX: 0.85, y: 0.85)
}
UIView.animate(withDuration: 0.4, delay: 0, usingSpringWithDamping: 0.85, initialSpringVelocity: 0) {
    cell.layoutIfNeeded()
    collectionView.collectionViewLayout.invalidateLayout()
    collectionView.layoutIfNeeded()
}
for (i, view) in row.collapsibleViews.enumerated() {
    UIView.animate(withDuration: 0.3, delay: 0.04 * Double(i), usingSpringWithDamping: 0.8, initialSpringVelocity: 0) {
        view.alpha = 1
        view.transform = .identity
    }
}
```

Collapse runs in sequence: fade the items out, then in the completion set `isHidden = true` and run the same height block with the collapse values.

- **`isHidden` set inside the block needs `performBatchUpdates` instead.** With a stack view's `isHidden` toggled inside `UIView.animate`, `invalidateLayout()` does not re-measure the cell and its neighbours never move (compositional layout with estimated heights; iOS 17.5, 26.5, 27.2). See [compound-cell-row-animation](compound-cell-row-animation.md).
- Create the collapsible views once and toggle them. Removing and re-adding them leaves nothing to animate from.

## Height in Custom Layout Views

`UIStackView` turns an animated `isHidden` into a height change. A view that positions its children in `layoutSubviews` (flow / tag layout) does not, and `invalidateIntrinsicContentSize()` called from `layoutSubviews` schedules a second pass after the animation block, so the parent jumps. Compute the target height first:

```swift
private var cachedHeight: CGFloat?

func precomputeIntrinsicHeight() {
    guard bounds.width > 0 else { return }
    let newHeight = computeHeight(for: bounds.width)
    guard cachedHeight != newHeight else { return }
    cachedHeight = newHeight
    invalidateIntrinsicContentSize()
}

override var intrinsicContentSize: CGSize {
    CGSize(width: UIView.noIntrinsicMetric, height: cachedHeight ?? computeHeight(for: bounds.width))
}
```

```swift
altViews.forEach { $0.isHidden = false; $0.alpha = 0 }
flowView.precomputeIntrinsicHeight()
flowView.setNeedsLayout()   // required even when the height is unchanged, or children keep old positions
UIView.animate(withDuration: 0.4, delay: 0, usingSpringWithDamping: 0.85, initialSpringVelocity: 0) {
    self.enclosingScrollView?.layoutIfNeeded()
}
```

Call `layoutIfNeeded()` on the nearest `UIScrollView` ancestor, found by walking up. It contains every view whose position changes; a fixed `superview?.superview` breaks when the hierarchy does.

## Text Expand / Collapse

`numberOfLines` reflows the text instantly while the frame animates, so collapsing snaps to three lines inside a box that is still tall. Keep `numberOfLines = 0` and animate a clipping container:

```swift
contentLabel.numberOfLines = 0
labelContainer.clipsToBounds = true
// label pinned top/leading/trailing to labelContainer; bottom at .defaultHigh so it yields
collapsedHeight = labelContainer.heightAnchor.constraint(lessThanOrEqualToConstant: ceil(font.lineHeight * 3))
```

Toggle `collapsedHeight.isActive` before the height block above. There is no "…" in this form, so show a chevron. To decide whether it is needed, see [overflow-detection](overflow-detection.md).

## Staggered Entrance

Trigger from `willDisplay`: `visibleCells` is still empty in `viewDidLoad` / `viewWillAppear`, and `viewDidAppear` feels late. Start when the push ends:

```swift
override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    entranceBaseDelay = transitionCoordinator?.transitionDuration ?? 0
}

override func viewDidAppear(_ animated: Bool) {
    super.viewDidAppear(animated)
    isEntranceComplete = true
}

func collectionView(_ cv: UICollectionView, willDisplay cell: UICollectionViewCell, forItemAt indexPath: IndexPath) {
    guard !isEntranceComplete, let cell = cell as? MyCell, entranceItems.insert(indexPath.item).inserted else { return }
    cell.card.transform = CGAffineTransform(translationX: -cv.bounds.width, y: 0)
    cell.card.alpha = 0.3
    UIView.animate(withDuration: 0.4, delay: entranceBaseDelay + Double(indexPath.item) * 0.1,
                   usingSpringWithDamping: 0.82, initialSpringVelocity: 0.3) {
        cell.card.transform = .identity
        cell.card.alpha = 1
    }
}
```

`delay:` is enough; no `Task.sleep` is needed. The view stays in its prepared state for the whole delay, although the model value already reads as final.

## Position Transformed Views With `bounds` + `center`

`frame` is undefined under a non-identity transform. A container that lays out children which may be scaled or dragged sets `bounds` and `center` in `layoutSubviews`, never `frame`; otherwise a layout pass during the animation makes them drift. Auto Layout already does this.
