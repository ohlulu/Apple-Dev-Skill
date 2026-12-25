# Card Zoom Transition (Card → Floating Detail)

A tapped card (thumbnail plus text) grows into a detail with *different* content and shrinks back into it. Read [zoomable-image-preview](zoomable-image-preview.md) first: its presentation style, source hiding, coordinate space, manual pan dismiss, and gesture rules all apply here and are not repeated.

## Prefer the Native Zoom Where It Fits

iOS 18's `preferredTransition = .zoom(options:sourceViewProvider:)` supplies the interruptible transition, the interactive dismiss gestures, and `ZoomOptions.alignmentRectProvider` for free. Build the transition yourself only when one of its limits applies:

- **Full screen only on iOS 18.** A sheet is forced to full screen, and the system puts an opaque background behind the destination, so a floating card over a dimmed backdrop is not possible.
- **On iOS 26, sheets zoom only from bar button items**, as documented. Test an arbitrary cell on the target OS before depending on it.
- **Deployment target below iOS 18.** A native path plus a fallback doubles the motion code.

## One Placement Model for Everything on the Surface

Move every view on the growing surface — the detail content and the source snapshot alike — with a uniform scale plus a top-left origin, applied as a transform. If the detail is laid out at final size and clipped by the growing surface, the crossfade blends two pictures at unrelated sizes. A frame change also does not scale the rendered content of a `snapshotView`; a transform does.

```swift
struct Placement: Equatable {
  var scale: CGFloat
  var origin: CGPoint        // top-left of the scaled frame, in surface coordinates

  static let resting = Placement(scale: 1, origin: .zero)

  static func widthFit(_ size: CGSize, toWidth width: CGFloat) -> Placement {
    Placement(scale: size.width > 0 ? width / size.width : 1, origin: .zero)
  }

  /// Scales `focus` (view coordinates) to cover `target` (surface coordinates), centres aligned.
  static func covering(_ focus: CGRect, target: CGRect) -> Placement {
    let s = max(target.width / focus.width, target.height / focus.height)
    return Placement(scale: s, origin: CGPoint(x: target.midX - focus.midX * s, y: target.midY - focus.midY * s))
  }

  /// Keeps a second view glued to one moving from `anchor` to `self`; identity when `self == anchor`.
  func relative(to anchor: Placement) -> Placement {
    let r = scale / anchor.scale
    return Placement(scale: r, origin: CGPoint(x: origin.x - anchor.origin.x * r, y: origin.y - anchor.origin.y * r))
  }

  func apply(to view: UIView) {
    let size = view.bounds.size
    view.transform = CGAffineTransform(scaleX: scale, y: scale)
    view.center = CGPoint(x: origin.x + size.width * scale / 2, y: origin.y + size.height * scale / 2)
  }
}
```

- **Present:** content starts at the placement over the source (next section), animates to `.resting`; the snapshot starts at `.resting` (it *is* the card) and animates to `Placement.resting.relative(to: start)`.
- **Dismiss:** content starts at its current placement and animates to the placement over the source; the snapshot starts at `current.relative(to: end)` and animates to `.resting`.
- **Why the snapshot never drifts:** both views interpolate linearly between their end points, so their scale ratio stays constant and a given picture point stays on the same surface point at every frame. Unit-test this at a few interpolation steps.
- **Dismiss from a drag:** the drag scales the whole surface by transform. Bake that transform into the surface frame, then set the content to `widthFit(bakedFrame.width)` — resetting the content to identity at the handoff shows it at full size, clipped, for one frame.
- **Layout passes while frozen:** while a transition or drag owns the placement, `viewDidLayoutSubviews` may update the content's `bounds` only. Re-centring it undoes the alignment mid-flight.

## Align a Focus, Not Just the Frame

Matching widths is not enough: the detail's image sits below its own header and is cropped to a different aspect ratio than the card's thumbnail, so the two images still land offset and crossfade as a double exposure. Let the source name a focus (the card's photo view) and the destination its counterpart (the detail's hero image), and place the content so the counterpart **covers** the focus — the same idea as `ZoomOptions.alignmentRectProvider`.

- **Cover, centres aligned.** `covering` scales by the larger ratio, like an aspect-fill image view, so no strip of the card photo is left uncovered; the surface clips the overflow. Images whose two boxes crop different dimensions still differ by the crop; the short crossfade window below absorbs that.
- **Fall back to `widthFit`** when either side has no focus, or when the destination focus is scrolled out of sight (its rect, converted into the content view, does not intersect the content's bounds). Aligning to an image the user cannot see drags the visible content off the surface.
- **Resolve both rects at transition time.** Convert the destination focus into the content view after the sheet's layout pass, and the source focus into the source view; a cached rect is stale after scrolling or a reload.

## Crossfade on Its Own Linear Animator

- **Run geometry and crossfade on separate animators of the same duration.** Geometry on the spring; the snapshot fade on a `.linear` `UIViewPropertyAnimator` whose block nests `UIView.animateKeyframes(withDuration: 0, …)` to confine the fade to a window. Keyframes nested directly in a spring animator do not land at their relative times — a 15 % window was observed running with the surface already near full size (iOS 26.5 simulator).
- **Fade only the snapshot; keep the content opaque beneath it.** The snapshot sits above the content, so its alpha `s` alone yields a true dissolve, `s·card + (1−s)·content`. Fading the content the opposite way at the same time does not: two layers at alpha `t` and `1−t` over the opaque surface leave `t(1−t)` of the surface showing (a quarter at the midpoint), so the picture washes toward the surface colour and flashes on landing.
- **Keep the window where the surface is still small** — suggest finishing the swap within the first ~15 % of a present and starting it no earlier than ~75 % of a dismiss. Text on the card and in the detail never coincides, so a crossfade over a large surface reads as a double exposure.
- **Stop both animators on every interruption** — a close during the present, a drag taking over, the sheet disappearing without the animators — and finish both from any test seam that jumps a transition to its end.

## Source Lookup Traps

- **Flush a pending reload before `cellForItem(at:)`.** `reloadData()` defers the reload to the next layout pass; until then `visibleCells` is empty and `cellForItem(at:)` returns `nil` even though the cell views are still on screen. Call `collectionView.layoutIfNeeded()` first, or the zoom silently degrades to the missing-source fallback.
- **The re-resolved source can be a different view.** After a reload, the dismissal may find another cell than the one hidden at presentation. Restore the previously hidden view's alpha before hiding the new one, or it stays invisible when reused.
- **Pass the view that owns the rounded corners** — the card's background view, not the cell or its `contentView` — so the surface's starting corner radius and the snapshot's outline match what the user tapped.
