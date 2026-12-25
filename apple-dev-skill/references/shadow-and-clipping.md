# Shadow, Clipping, and Layers

## A Shadow Does Not Appear

- **Something clips it.** Any ancestor with `clipsToBounds = true` cuts the shadow silently. Walk from the shadowed view up to the scroll view. Cells and their `contentView` do not clip by default (iOS 17.5, 26.5, 27.2), so look for code or a corner radius that turned it on.
- **No room.** Offset (0, 4) with radius 12 reaches ~16pt below and 12pt to the sides. Leave that margin inside the nearest clipping ancestor, which is often the scroll view itself.
- **No background.** If the color is applied later by a theme call, the view renders transparent until then. Set a default in `init`, and re-apply it in `configure` for reused cells.

## Shadow Plus Rounded Content

Clipping content to a corner radius also clips the shadow, so split them: the outer view holds the shadow and does not clip; the inner view holds `cornerRadius` and `clipsToBounds = true`. A plain `UIView` with only a background color needs no split, because `cornerRadius` rounds `layer.backgroundColor` without clipping.

Set `shadowPath` in `layoutSubviews`. Without it, Core Animation derives the shape from the alpha channel on every frame.

## `UILabel` Ignores `cornerRadius`

A label paints its `backgroundColor` into the layer's contents, not into `layer.backgroundColor`, so a radius without clipping leaves a sharp rectangle, and clipping removes the shadow. Build pills and badges as a `UIView` that owns fill, radius, and shadow, with a clear label inside. The same applies to any view that fills itself in `draw(_:)`.

## A Border Draws Over Subviews

`layer.borderWidth` is composited above every sublayer, so a "Recommended" pill or close button that straddles the edge gets a line through it. Put the border on a separate view, pinned to the container with interaction disabled and added before the overlapping view. State changes then target that view's `borderColor`.

## Each View Sizes Its Own Layers

Update a gradient or shape layer's `frame` and `path` in the `layoutSubviews` of the view that owns it:

```swift
private final class GradientBackgroundView: UIView {
    let gradientLayer = CAGradientLayer()
    // init: layer.addSublayer(gradientLayer)
    override func layoutSubviews() {
        super.layoutSubviews()
        gradientLayer.frame = bounds
    }
}
```

Reading a nested child's bounds from a cell's `layoutSubviews` gives zero on first display, and the gradient is invisible until the cell is reused. "Works the second time" is the sign. The same pass can also animate by itself → [implicit-animations](implicit-animations.md).

## Color Seam in a Sheet (iOS 26)

A list with the same opaque background as the sheet's root view shows a faint edge where the list starts, because two layers of one color go through the sheet's material. Set the list's `backgroundColor = .clear` and let the root view be the only background. Full-screen presentations are not affected.
