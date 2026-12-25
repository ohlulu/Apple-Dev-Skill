# Custom Animated-Image Playback in UIImageView Subclasses

For a `UIImageView` subclass that delivers decoded frames through `image` updates (`SDAnimatedImagePlayer`, a display link plus frame buffer), and for screens that play many animations at once. Not for `animationImages` or SwiftUI.

## Never Override `isAnimating`

When `isAnimating` returns `true`, UIKit assumes a native `animationImages` animation owns the layer contents and skips the write (`UIImageView._updateState`, iOS 17.4 disassembly). A subclass that reports its own engine state there freezes itself: frames arrive on schedule, `super.image = frame` runs on main, `borderWidth` changes still render, and the screen shows the first frame forever.

Expose engine state as a separate property (`isPlaying`). `SDAnimatedImageView` overrides `isAnimating` safely only because it renders through `displayLayer:` and bypasses the `image` setter.

## Pausing When Invisible Needs Its Own Resume

UIKit gives descendants no callback when an *ancestor* becomes visible again. `UICollectionView` (iOS 15+) hides off-screen cells in place, so `didMoveToWindow` never fires, and un-hides them for the same index path without reconfiguring. Pausing on invisible and resuming on a UIKit hook therefore freezes the most common case: scroll out, scroll back.

Run a low-frequency timer only while the view wants to play, has an engine, and is not visible. Each tick rechecks visibility; it resumes playback and cancels itself. Schedule it on `RunLoop.main` in `.common` modes, because re-display happens mid-scroll, and invalidate it in `deinit`.

## Many Animations on Screen

- One display link for all players, stopped when none wants frames. `CADisplayLink` retains its target, so register through a weak proxy.
- One decoder per (asset, pixel size), shared between cells.
- Decode off main, then assign all of a tick's frames in one main-thread pass so that they land in one commit.
- Lower the rate while `isLowPowerModeEnabled`.
- Above 60 Hz on ProMotion iPhones, Info.plist also needs `CADisableMinimumFrameDurationOnPhone = true`; `preferredFrameRateRange` alone stays capped.

## Frames Delivered but the Screen Is Frozen

1. Log wants-playing, visible, and engine state at play time.
2. Hash a prefix of each frame's `cgImage.dataProvider` bytes, to rule out identical pixels.
3. Toggle `layer.borderWidth` per frame. Flashing proves that the layer renders and isolates the fault to the image write.
4. If 1–3 pass, UIKit is skipping the write: check `isAnimating`, then `isHighlighted`.
