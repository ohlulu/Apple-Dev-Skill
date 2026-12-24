# iOS 27 Behavior Changes — Catalog

Deltas between iOS 26 and iOS 27 seen in a shipping SwiftUI app, and how to look
for more. Observed on the 26.5 and 27.2 simulators. Foldable-specific behavior
lives in `iphone-duo`; iOS 26 deltas in `ios-26-behavior-changes`.

## Vision Text Recognition

**`VNRecognizeTextRequest` returns different, often worse text under the same
revision number.** Same binary, 760 app screenshots, revision 3 on both: exact
matches on the title field fell from 641 to 481 of 742. Pinning the revision
does not help, because the model behind the number changed.

- Mixed lines lose the CJK half: `Downtown 溫哥華` → `Downtown EB#`. In 53 of 65
  such lines no CJK was left.
- Icons next to text come back as characters: names ending in `★ ☆ • *` went
  from 3 to 38.
- One full-height screenshot was read correctly only after `regionOfInterest`
  was cut to 80% of its height. Across 80 portrait screenshots, reading in
  bands recovered about a sixth of the loss and broke inputs that had worked.
- Language order, auto-detect, language correction, custom words and minimum
  text height did not recover the loss. Measure on your own images before
  adopting any setting.

The raw count overstates the loss: expected values recorded from the old model
carry its typos. In a hand-read sample of 40 changed values, 26 were worse, 9
better, 5 unclear.

**Tests that replay recorded OCR output stay green through this.** They test the
parser, not Vision. The same holds for any system model (Speech, Natural
Language). On a new OS, run the live request over the image corpus on both
versions. A plain executable is enough: compile the production sources with
`swiftc -target arm64-apple-ios<min>-simulator` and run it with
`xcrun simctl spawn <udid> <binary>`.

## Tab Bar Delegate and SwiftUI `TabView`

SwiftUI's backing controller asks `shouldSelectTab` on 27.2 and
`shouldSelect viewController` on 26.5, and with `Tab` content `viewControllers`
was not usable on 27.2. Code that inspects the backing controller needs both
paths. See `tab-bar-action-button`.

## Toolbar Items

- `.topBarPinnedTrailing` is iOS 27.0; `toolbarVerticalBehavior` and
  `toolbarVerticalCompressionBehavior` are 27.1. Each needs an availability
  check and a decided fallback.
- On iOS 26.5 a `.topBarTrailing` item sat left of a `.primaryAction` group even
  when declared after it. Give all trailing items one placement if their order
  matters in the fallback.

## Upgrade Procedure

1. **List runtimes and devices first**: `xcrun simctl list runtimes`. A plan
   that promises the minimum supported OS needs that runtime installed; test on
   it early, and tell the owner it is in use so no cleanup removes it.
2. **Keep a baseline before editing**: full test results on the old and the new
   OS, a copy of the old `.app`, and a seeded data set. A change of the test
   simulator's OS is itself a behavior change, so run the full suite after it.
3. **Treat one odd red test as a possible OS regression**, not a flake, until
   the same commit has run on both versions.
4. **Scope a system regression narrowly.** `withKnownIssue { … } when: { … }`
   with an availability check and the exact case keeps the assertion live on
   the old OS and fails once the new one is fixed.
5. **Separate app from system with a minimal app.** One file built with `swiftc`
   plus a hand-made `.app` folder and Info.plist takes a minute. If it shows the
   same behavior, it is the system default: decide whether to accept it before
   writing any compensation.
6. **Use a passing minimal app only to discard options.** Then run the winner in
   the real app through its hardest transition, before building on it.
