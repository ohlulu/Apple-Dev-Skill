# Size-Change Traps in SwiftUI

What breaks when a screen changes size while it is in use: rotation, iPad window
resizing, opening a foldable, a larger text size. The first layout is usually
fine; the bug needs a non-default state and then a change.

**Not for**: iPhone Duo poses, bars and sheets (→ `iphone-duo`).

## `.paging` Drifts Where Both Sides Have a Safe Area Inset

On a notched iPhone in landscape, pages sized to the container land 31 pt
further off with every page, so text is cut on one side and the next page shows
on the other. Page 1 is always right, and the last page is pushed back by the
scroll limit, so check a middle page. Same result on iOS 26.5 and 27.2, with
`containerRelativeFrame` and with a `GeometryReader` width.

```swift
.scrollTargetBehavior(.viewAligned(limitBehavior: .alwaysByOne)) // iOS 18+
```

With `.scrollTargetLayout()` on the stack, every page landed exactly. iPhone Duo
has an inset on one side only and does not show the drift, so test a regular
iPhone too.

## A Sheet Can Lose Its `@State` While Staying Open

Rotation can rebuild a presented sheet's content: the sheet stays up and its
`@State` returns to the initial values, which looks like the user's input was
discarded. It happened when `.sheet` was attached to a view inside a container:

| Where `.sheet` is attached, app in a `TabView` | iPhone Duo 27.2 | iPhone 27.2 | iPhone 26.5 |
|---|---|---|---|
| Outside any scroll view or `GeometryReader` | kept | kept | kept |
| Inside `GeometryReader`, `ScrollView`, `LazyVStack` | **lost** | kept | kept |
| Inside `List` | **lost** | kept | **lost** |

On the Duo, removing the `TabView` kept the state inside `GeometryReader`,
`ScrollView` and `List` alike, so the loss needs both. Detents made no
difference.

**Fix**: attach `.sheet` outside the scrolling container, or keep the unsaved
input in the presenter and pass it in. When the presenter creates that model at
tap time, present with `.sheet(item:)`: `isPresented` plus an optional model set
in the same action produced an empty sheet.

## A Text Field That Changes Container Loses Focus

`if compact { fieldsInScrollView } else { fieldsAbove }` creates a new field on
rotation. Bound text survives; focus and keyboard do not. Use one enum
`@FocusState` for both branches and assign it again after the switch. If the
value is already `nil` when `onChange` of the layout flag runs, observe layout
and focus together as one `Equatable` value and restore from the old one.

## Clipping Does Not Limit Taps

`.clipped()` and `.clipShape` only cut the drawing. A `scaledToFill` image keeps
taking taps over its full overflow, and a new column count or cell width can
move that overflow onto a neighbouring button while the screenshot looks
perfect. After clipping a filled image in anything tappable, add
`.contentShape(Rectangle())`. An accessibility frame larger than the visible
cell is the sign.

## Images Decoded for the Old Size

A cell that grows keeps the thumbnail decoded for its earlier size. Make the
target pixel size part of the load identity (→ `cell-image-loading`).

## Large Text

- A compact `DatePicker` does not shrink below its natural width. Beside a label
  at the largest accessibility size it widened the whole form and pushed the
  title and Close off screen. Stack the row with `AnyLayout` when
  `dynamicTypeSize.isAccessibilitySize`.
- Fixing such an overflow squeezes text that had been spilling out. Check the
  same screen again at the large **and** the default size.
- For a row of pills or badges, wrap; `minimumScaleFactor` still truncated the
  longest one.
- Read `dynamicTypeSize` in the page and pass it into a toolbar item. The view
  inside the item took the non-accessibility branch at the largest size.

## `TabView` Runs `onAppear` on Every Return

Replacing a keep-alive container (`ZStack` with opacity) with `TabView` keeps
state but calls `onAppear` and `.task` each time the tab is shown again. Guard
autofocus, analytics and first-load work that assumed it runs once.

## Verifying State Is Kept

Change a value, record it, resize, then compare that same value. Keep the check
off the first page and off the default value, and require the content to be
present: a sheet that is still open, or a segment that is still selected, passed
while the content underneath had been reset.
