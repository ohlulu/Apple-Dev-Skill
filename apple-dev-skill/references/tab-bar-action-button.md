# Action Button Inside the Tab Bar

A centre `+` in the system tab bar that opens something and never becomes the
selected tab. SwiftUI and UIKit; checked on iOS 26.5 and 27.2 simulators.

**Not for**: an ordinary tab, or an action that fits in a toolbar.

## Refuse the Tab in the UIKit Delegate

SwiftUI can only undo a selection, not refuse it:

- A binding whose setter ignores the action tab leaves the app showing the
  action tab's empty page, because UIKit has already switched.
- Setting the old value back in `onChange` works, but the selection indicator
  visibly jumps, with animations disabled too.

Keep SwiftUI's `TabView`, put an object in front of the
`UITabBarControllerDelegate` SwiftUI installed, return `false` for the action
tab, and forward everything else.

```swift
@MainActor
final class ActionTabInterceptor: NSObject, UITabBarControllerDelegate {
    let actionIndex: Int
    var onAction: () -> Void = {}
    private nonisolated(unsafe) weak var original: (any UITabBarControllerDelegate)?

    init(actionIndex: Int) { self.actionIndex = actionIndex }

    func attach(to controller: UITabBarController) {
        guard controller.delegate !== self else { return }
        original = controller.delegate
        controller.delegate = self
    }

    func tabBarController(_ c: UITabBarController, shouldSelectTab tab: UITab) -> Bool {
        if c.tabs.firstIndex(of: tab) == actionIndex { onAction(); return false }
        return original?.tabBarController?(c, shouldSelectTab: tab) ?? true
    }

    func tabBarController(_ c: UITabBarController, shouldSelect vc: UIViewController) -> Bool {
        if c.viewControllers?.firstIndex(of: vc) == actionIndex { onAction(); return false }
        return original?.tabBarController?(c, shouldSelect: vc) ?? true
    }

    override nonisolated func responds(to s: Selector!) -> Bool {
        super.responds(to: s) || original?.responds(to: s) == true
    }
    override nonisolated func forwardingTarget(for _: Selector!) -> Any? { original }
}
```

- **Implement both `shouldSelect` methods.** For SwiftUI's `TabView`, iOS 27.2
  asked the `UITab` one and iOS 26.5 the view-controller one. With only the
  newer method the button selects its empty page on 26.5.
- **Identify the tab through `tabs` on iOS 27.** `viewControllers` was not
  usable there with SwiftUI `Tab` content.
- **Attach from inside a tab.** A small `UIViewControllerRepresentable` whose
  controller calls `attach` in `viewIsAppearing`; only there is
  `tabBarController` set.
- **Hold the interceptor in `@State`**: `UITabBarController.delegate` is weak.

This depends on `TabView` being backed by `UITabBarController`, which is not
documented. Cover it with a test that hosts the real tab view, asks the
delegate, and expects the selection not to move. That test cannot notice UIKit
no longer asking the delegate; tap the button once per new OS version.

## Do Not Rebuild the Container for This

Hosting the pages in your own `UITabBarController` also refuses cleanly in a
small test app. In a real app it lost behaviour `TabView` provides:

- A pager on its second page stayed blank after opening an iPhone Duo (3 of 3;
  `TabView` 0 of 3).
- `.toolbarVisibility(.hidden, for: .tabBar)` on a pushed page did nothing.
- Code that restored focus after a layout change stopped working, because focus
  was already gone when `onChange` ran.
- On iOS 26.5, changing `UITab.title` left `accessibilityLabel` at the old
  value.

If a project already hosts pages this way, never forward the environment with
`.environment(\.self, context.environment)`: the hosted pages vanished from the
accessibility tree. Environment values and `@Observable` objects already reach
the nested hosting controllers without it.
