# Testing UIKit Screens and UI-Test Readiness

## Screen Tests

Build the screen through its real composer, replace only the loaders, drive it through the lifecycle, and assert what is rendered. Use loader spies that record requests and let the test complete, fail, or observe the cancellation of each one; never sleep. Assert in a teardown block that the controller and its spies are deallocated; that is where a retain cycle in the wiring shows.

```swift
extension UIViewController {
    func simulateAppearance() {
        loadViewIfNeeded()
        beginAppearanceTransition(true, animated: false)
        endAppearanceTransition()
    }
}

extension ListViewController {
    @discardableResult
    func simulateItemVisible<T: UITableViewCell>(at row: Int, section: Int) -> T? {
        guard section < tableView.numberOfSections, row < tableView.numberOfRows(inSection: section) else { return nil }
        let indexPath = IndexPath(row: row, section: section)
        guard let cell = tableView.dataSource?.tableView(tableView, cellForRowAt: indexPath) as? T else { return nil }
        tableView.delegate?.tableView?(tableView, willDisplay: cell, forRowAt: indexPath)
        return cell
    }
}
```

Wrap every interaction in a helper like these, so that tests read in feature language. `UIRefreshControl` is unreliable outside a window; swap in a small fake in the test helpers and keep the target/action wiring.

Cases that find real bugs in lists with async rows:

- a request completes after its cell was reused
- visible → not visible → visible again
- a load-more error keeps the existing rows, a retry clears it, and a second trigger while loading sends nothing

## Layout Tests

Host the view in a visible `UIWindow`. Outside one, changing a constraint's `constant` may not propagate through nested stacks, and the test asserts on old frames.

Bugs caused by width changing over several passes (split view plus scroll view) usually heal in a test window, even with the real controller at production sizes. Confirm that a layout test fails on the broken code before you trust it; if it cannot fail, verify on screen instead of building a bigger harness.

## `async` Tests That Abort the Bundle (Xcode 26+)

An `async` test that returns while a `Task` it started is still running can abort with SIGABRT in `_swift_task_dealloc_specific`. In the log, test N starts, then test N+1 starts, with no result between them. It typically happens when a real screen starts long-lived observation tasks.

- Prefer a synchronous test with `XCTestExpectation`.
- Otherwise await every task before returning. Cancelling is not enough, and `addTeardownBlock` runs too late.

## Making an App Ready for XCUITest

The test runs in another process and reaches the app only through launch arguments and environment. Pass one argument (`--ui-testing`). When the app sees it, before touching any state, it:

1. **Points every store at a test-only location and wipes it before opening anything**: files, a `UserDefaults` suite, a Keychain service. Wiping after opening leaves the handle, and an SQLite WAL, on old data.
2. Skips migrations.
3. Uses a test backend or stubs.
4. Compiles all of this only in Debug.

Find elements by `accessibilityIdentifier`, never by label; labels change with language and copy. When a launch argument triggers work without UI, expose its completion as an element and wait for that.
