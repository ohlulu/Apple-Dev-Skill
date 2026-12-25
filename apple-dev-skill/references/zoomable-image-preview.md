# Zoomable Image Preview (Hero + Pan Dismiss)

A tapped image grows into a full-screen viewer with a blurred backdrop, pinch and double-tap zoom, and a follow-finger pan that shrinks it back into its source.

**Not for**: a plain full-screen image (use an ordinary modal) or a card opening *different* content (→ [card-zoom-transition](card-zoom-transition.md), which builds on this file).

## Pieces and Ownership

| Piece | Rules |
|---|---|
| `HeroSource` (protocol on the source view) | gives frame, image, corner radius, and `heroIsHidden` |
| Preview VC | holds its transitioning delegate **strongly** (UIKit's property is weak) and the source **weakly** |
| Transitioning delegate | returns present and dismiss animators; no interaction controller |
| Animators | move a snapshot inside `transitionContext.containerView` |
| Pan recognizer | on `self.view`, not the scroll view; its snapshot lives in `self.view`, so dismissing collects it |

```swift
@MainActor protocol HeroSource: AnyObject {
  func heroFrame(in coordinateSpace: UICoordinateSpace) -> CGRect
  var heroImage: UIImage? { get }
  var heroCornerRadius: CGFloat { get }
  var heroIsHidden: Bool { get set }   // implement as alpha 0 / 1
}
```

- Hide the source with `alpha`. `isHidden` triggers a layout pass in a containing stack view and moves the source frame before the animation starts.
- Restore it on every exit: cancelled present, pan commit, close-button dismiss.
- Convert frames to `containerView`, not the window; they diverge in Stage Manager and during rotation.

## Presentation Style

Use `.overFullScreen` with `modalPresentationCapturesStatusBarAppearance = true`. `.custom` without a presentation controller removes the presenter from the window after the transition, so the blur has nothing behind it and renders flat grey.

## Centring the Zoomed Image

Two `UIScrollView` behaviors break the obvious approaches:

- **Setting `frame` on the zoom view inflates `bounds`.** The scroll view zooms by transform, and `frame` is undefined under one. Set `bounds.size`.
- **`layoutSubviews` resets the zoom view's origin to (0, 0)**, so a manual `center` lasts one frame. Centre with `contentInset`.

```swift
// viewDidLayoutSubviews; must be idempotent
if previewImageView.bounds.size != imageSize { previewImageView.bounds.size = imageSize }
scrollView.contentSize = imageSize
let fit = min(view.bounds.width / imageSize.width, view.bounds.height / imageSize.height)
scrollView.minimumZoomScale = fit
scrollView.maximumZoomScale = fit * 4
if abs(scrollView.zoomScale - fit) > 0.0001 { scrollView.zoomScale = fit }
snapToCenterIfAtRest()

func scrollViewDidZoom(_ scrollView: UIScrollView) {
  let content = previewImageView.frame.size   // reading frame is fine
  let h = max(0, (scrollView.bounds.width - content.width) / 2)
  let v = max(0, (scrollView.bounds.height - content.height) / 2)
  scrollView.contentInset = UIEdgeInsets(top: v, left: h, bottom: v, right: h)
  scrollView.isScrollEnabled = scrollView.zoomScale > scrollView.minimumZoomScale + 0.001
}

// The scroll view does not move its offset to honor a new inset. Also call from scrollViewDidEndZooming.
func snapToCenterIfAtRest() {
  let content = previewImageView.frame.size
  guard content.width <= scrollView.bounds.width + 0.5, content.height <= scrollView.bounds.height + 0.5 else { return }
  scrollView.contentOffset = CGPoint(x: -scrollView.contentInset.left, y: -scrollView.contentInset.top)
}
```

Keep the inset symmetric: top/left only looks right at first and drifts after a pinch round trip.

For a circular image, set `cornerRadius = min(imageSize.width, imageSize.height) / 2` and `clipsToBounds = true` once. The zoom transform scales it with the view, so it stays a circle at every zoom level.

If the image is still off centre, log `bounds`, `frame`, `center`, `zoomScale`, `contentInset`, and `contentOffset` per layout pass before changing anything. An inflated `bounds` or a reset `center` names the cause.

## Pan to Dismiss

`UIPercentDrivenInteractiveTransition` scrubs one fixed path, so it cannot damp x, scale, and fade the backdrop independently. Drive a snapshot by hand:

```swift
case .began:
  // remove any previous snapshot, snapshot previewImageView in `view`, hide previewImageView
case .changed:
  let dragY = max(0, translation.y)
  let progress = min(1, dragY / 220)
  let scale = 1 - progress * 0.4
  snapshot.transform = CGAffineTransform(translationX: translation.x * 0.5, y: dragY).scaledBy(x: scale, y: scale)
  setBackdropAlpha(1 - progress)
case .ended, .cancelled, .failed:
  let commit = translation.y / 220 >= 0.35 || velocity.y > 900
```

```swift
func commitPanDismiss(_ snapshot: UIImageView) {
  let target = heroSource?.heroFrame(in: view) ?? panStartFrame
  UIView.animate(withDuration: 0.28, delay: 0, options: [.curveEaseInOut, .beginFromCurrentState]) {
    snapshot.transform = .identity
    snapshot.frame = target
    snapshot.layer.cornerRadius = self.heroSource?.heroCornerRadius ?? 0
    self.setBackdropAlpha(0)
  } completion: { _ in
    self.heroSource?.heroIsHidden = false
    self.dismiss(animated: false)      // true would run the dismiss animator on top
  }
}
```

A new pan can begin during the spring-back of a cancelled one. Every completion checks `panSnapshot === snapshot` before clearing shared state, or it drops the new gesture's snapshot and leaves a view behind.

### Sharing Touches With the Scroll View

```swift
func gestureRecognizerShouldBegin(_ g: UIGestureRecognizer) -> Bool {
  guard g === dismissPan else { return true }
  guard scrollView.zoomScale <= scrollView.minimumZoomScale + 0.001 else { return false }
  let v = dismissPan.velocity(in: view)
  return abs(v.y) >= abs(v.x)   // not v.y > 0: the first sample is often (0, 0) and would fail the whole touch
}

func gestureRecognizer(_ g: UIGestureRecognizer, shouldRecognizeSimultaneouslyWith other: UIGestureRecognizer) -> Bool {
  g === dismissPan
}
```

Also set `scrollView.bounces = false`, `isScrollEnabled = false` at rest, and `contentInsetAdjustmentBehavior = .never`.

## Third-Party Croppers

- **Blank screen after dismissal.** Some controllers (TOCropViewController) set `transitioningDelegate = self` in `init`, and their dismiss animator reparents the presenter. That breaks any style but `.fullScreen`. Set `cropVC.transitioningDelegate = nil` before presenting.
- **White corners.** A circular crop stored as JPEG loses its alpha. Give the preview a corner radius and `clipsToBounds`.

## Before Calling It Done

- [ ] Centred on open, and again after pinch in, pan, pinch out.
- [ ] Slowly released short drag (~50 pt; 77 pt commits) springs back with the backdrop and close button restored.
- [ ] Slow drag past the threshold, a short fast flick, and the close button each land on the source with one animation.
- [ ] After five open/dismiss rounds, the source is visible and no snapshot remains.
