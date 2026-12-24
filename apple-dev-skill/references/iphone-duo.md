# iPhone Duo

Making an existing iPhone app work on the foldable iPhone (iOS 27.1+, Xcode
27.1+). Apple documents the APIs; this file holds what a layout pass over a
real app showed that the documents do not say.

**Not for**: rotation, paging, focus and sheet-state traps that also hit other
devices (→ `size-change-traps`), or an action button inside the tab bar
(→ `tab-bar-action-button`).

Evidence below is from the iPhone Duo **simulator**, iOS 27.2. Nothing was
checked on hardware; say so in any report that relies on it.

## Read Apple's Sources First

- Articles, as Markdown: append `.md` to
  `https://developer.apple.com/documentation/technologyoverviews/preparing-your-app-for-iphone-duo`
  and `…/adjusting-bar-behavior-on-iphone-duo`, plus the HIG page
  `designing-for-iphone-duo`.
- Apple's own agent skills ship inside Xcode: `xcrun agent skills export`.
  `app-resizability` and `swiftui-whats-new-27` are the relevant ones.
- Check every new API name in the installed `.swiftinterface` before using it.
  The exported skill for Xcode 27.2 says `toolbarMinimizeBehavior`; the SDK
  declares `toolbarMinimizationBehavior`.

An app built with Xcode 26 does not extend under the status bar and camera, so
judge nothing until it is built with 27.1 or later.

## Poses

| Pose | Window (pt) | Bars | Horizontal / vertical size class |
|---|---|---|---|
| Closed portrait | 466×678 | vertical, camera side | compact / regular |
| Closed landscape | 678×466 | vertical, camera side: left or right | compact / **compact** |
| Open landscape | 951×669 | vertical, right edge | regular / regular |
| Open portrait | 669×951 | horizontal | regular / regular |
| Half-folded landscape | inner display | vertical, right edge | regular / regular |
| Half-folded portrait | inner display | horizontal | regular / regular |

- Closed landscape breaks the most screens. Closed landscape has two
  directions; check both, because the bars and the camera change sides.
- Size classes separate closed landscape from the rest, but not open from
  half-folded, nor landscape from portrait when open. Use the container's size
  there. Inside a sheet the horizontal class stayed compact in every pose.
- Every other iPhone is a control. Before calling a truncated label normal,
  compare the same screen on a current iPhone.

## Bars

**A text-only button does not move to the vertical bar.** It stays in a
horizontal bar, and in poses with vertical bars that horizontal bar hides when
the content scrolls, taking Cancel and Save with it. Pin it on forms:

```swift
if #available(iOS 27.0, *) {
    content.toolbarMinimizationBehavior(.never, for: .navigationBar)
}
```

Leave browsing screens on the system default.

**A full-width horizontal pager shows its neighbouring page behind the vertical
bar.** Pages are as wide as the safe area, but the scroll view draws outside it.
Mask it to the horizontal safe area, and give the area behind the bar its own
background, because the mask also removes the page's:

```swift
.mask { Rectangle().ignoresSafeArea(edges: .vertical) }
```

**Do not raise the keyboard automatically in closed landscape.** It covers most
of the vertical tab bar, and the user cannot leave the tab.

## Sheets

**A sheet with uneven side margins on a closed Duo is the system default, not a
layout bug.** The system insets the sheet by 76 pt on the bar side even when the
sheet has no bar at all; open poses inset 0. Do not pad the other side to match.

`toolbarVerticalBehavior(.disabled)` (iOS 27.1) removes the inset. Apple
describes it for a sheet whose only control is Close. It costs height: the
sheet now starts below the camera, so in closed landscape with the camera on
the left a four-row sheet lost part of its last row, and `.medium` sheets got
shorter in closed portrait. Check both landscape directions and every detent
before shipping it, and apply it per sheet, not app-wide.

## Low Height

Closed landscape leaves 466 pt. Add up the fixed parts (header, pinned footer,
inputs above a list, keyboard) before styling the content; a form with a header
and a footer had about one field visible with the keyboard up. Branch on
`verticalSizeClass == .compact` and change the structure:

- Pinned Save footer → move Save into the header.
- Inputs above a list → scroll them with the list (then read the focus rule in
  `size-change-traps`).
- Image above text → side by side with `AnyLayout`.
- Fixed `VStack` in a popover, or a sheet without a scroll view → `ScrollView`
  with `.scrollBounceBehavior(.basedOnSize)`. A popover taller than the window
  loses rows at both ends, and the selected row may be one of them.
- `Menu` rows with subtitles → titles only. Four title-and-subtitle rows did
  not fit, and the last was cut off.

A square image sized by width alone is taller than the page in both landscape
poses. Cap its height to the page too.

A caption placed in the empty band under a fitted photo ends up on top of the
photo in landscape. Give it a material background, and test with a real photo:
flat-colour fixtures hide this.

## Opening and Closing

Opening or closing moves the app to another display. A lazy stack is briefly
empty during the move, so a horizontal pager falls back to page 1 while its
selection still says page 2. Rotating on one display does not do this.

```swift
.onScrollGeometryChange(for: CGFloat.self, of: \.contentSize.width) { old, new in
    guard old == 0, new > 0, let selection else { return }
    proxy.scrollTo(selection, anchor: .center)
}
```

Test closed → open directly, starting from a page that is not the first. A tour
through every pose in order passed on the same build that failed this. Assert on
the page's content, never on the selected segment, which stays correct.

## Checking a Screen

Screenshots miss half of what breaks. For each screen and pose:

1. Look at the screenshot: clipping, overlap, the last row scrolled clear of
   floating buttons (`safeAreaInset`, not `overlay`).
2. Tap the controls that sit next to images, and read element frames for
   negative or off-window values.
3. Scroll forms to the end and confirm Save is still there.
4. Repeat at the largest accessibility text size in closed portrait, and open
   bar menus at that size in open portrait, where one ran off the left edge.
5. Change something unsaved in a sheet, change pose, and compare the value. In a
   `TabView` app this loses input on the Duo that other iPhones keep (→
   `size-change-traps`).

Write `not checked` for a cell nobody looked at. Split View works in the
simulator (long-press the app icon on the home screen), and the app needs
checking on both sides.
