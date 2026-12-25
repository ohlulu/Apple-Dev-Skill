# Implicit Animations

Motion that fires without a `UIView.animate` block you wrote. Several visible symptoms are often one cause: intermediate frames of a single layout pass. For motion you want, see [animation](animation.md).

## What Animates by Itself

| Assignment | Animates? | To stop it |
|---|---|---|
| Property of a **standalone** `CALayer` (`CAGradientLayer.colors`, `frame`) | Yes, ~0.25s | `layer.actions = ["colors": NSNull(), "bounds": NSNull(), "position": NSNull()]` |
| Property of a view's **own** backing layer | No, UIKit silences it outside `UIView.animate` | nothing; its `actions` dictionary has no effect |
| `UISegmentedControl.selectedSegmentIndex` | Yes, the pill slides | fix the layout cause first (below); then `UIView.performWithoutAnimation` |
| `UISwitch.isOn` | No; only `setOn(_:animated: true)` | nothing |
| `UILabel.text`, `UIImageView.image` | No | look at the parent's layout or opacity |
| Diffable `apply(animatingDifferences: true)` onto an empty data source | Yes, every row is an insertion | [list-composition](list-composition.md) → "First-Apply Animation Gate" |

`NSNull` in `actions` is permanent: `UIView.animate` and `CATransaction` do not bring the animation back; only an explicit `CAAnimation` does. When a layer should animate some changes, leave `actions` alone and wrap the others in `CATransaction.setDisableActions(true)`.

`UIView.performWithoutAnimation` does not stop standalone layers. A recursive `removeAllAnimations()` sweep hides a cause upstream.

## Content Grows From the Top-Left Corner on Appearance

An animation block captured a view while its frame was `.zero`. Three triggers look identical:

| Trigger | Fix |
|---|---|
| A bind callback ran `UIView.animate` during `viewDidLoad` | bind after load (below) |
| A view was created inside an animated update | first layout outside the block (below) |
| iOS 26.0–26.4 column swap, or 26.0–26.1 push | [split-view-controller](split-view-controller.md) → "Detail Swap Settles In" |

**Empty-body test**: replace the controller's `viewDidLoad` with only a background color. Still grows → the swap mechanism. Instant → your content path.

### Bind After Load

```swift
override func viewDidLoad() {
  super.viewDidLoad()
  setupUI()
  viewModel.loadSettings()             // synchronous; no listener yet
  syncFieldsFromDraft()
  refreshDirtyState(animated: false)
  bindViewModel()                      // the first onChange is now a real user change
}
```

With `bindViewModel()` before `loadSettings()`, the synchronous load fires `onChange` while `view.frame` is `.zero`. The callback's `UIView.animate` captures every subview at zero, and the whole panel expands from the origin, not only the view being animated. For an async load, apply the view model's *current* state in `viewDidLoad` before starting the task.

### Views Created Mid-Update

A view created during an animated update takes its first frame outside the animation; only its entrance belongs inside. Prefer creating it at configure time and toggling `isHidden`. When it must be lazy:

```swift
UIView.performWithoutAnimation {
    badge.frame = badgeFrame
    badge.layoutIfNeeded()
}
badge.alpha = 0
UIView.animate(withDuration: 0.1) { badge.alpha = 1 }
```

This is the source-level fix, not a suppression: the view never had a from-state worth animating.

## Symptom Stacking

If each suppression reveals another animation (a slide, then rows, then a gradient, then a switch), the earlier layers were workarounds. Work down this ladder, cheapest first, before writing another fix:

1. **Empty-body test**, above. It rules out half the candidates in one build.
2. **Find a sibling that does not show the bug** on the same path. The difference between the two is the cause, even when it looks unrelated.
3. **Bisect `viewDidLoad`** to one line and follow what it calls.
4. **Release notes and web search** with the exact API name. Re-run step 1 after adopting a community fix: a real platform bug can match your symptom while your trigger is different.
5. **Log geometry** (`frame`, `bounds`, `transform`) of the suspect views on every layout pass.
6. **Run the same code on another iOS version.** If both animate, it is your code.

Instruments' Core Animation profiler answers step 5 with keys and durations; suggest it to the user rather than driving it.

Re-derive the reason from current code, not from commit messages: a commit can be right about the change and wrong about why it worked.
