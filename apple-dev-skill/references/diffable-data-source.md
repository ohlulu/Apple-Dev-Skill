# Diffable Data Source

Use diffable for any new list. Choose a manual data source only for a measured performance reason (tens of thousands of rows, where each apply pays the diff). Where diffable sits in a row-controller architecture → [list-composition](list-composition.md).

## Identifier: Use the ID, Look Up the Model

The snapshot diff handles **identity** (insert, delete, move). A changed field on the same row is **content**, and content needs an explicit `reconfigureItems` or `reloadItems`.

```swift
private var dataSource: UICollectionViewDiffableDataSource<Section, Product.ID>!
private var products: [Product.ID: Product] = [:]

func updateStock(_ id: Product.ID, to stock: Int) {
    products[id]?.stock = stock
    var snapshot = dataSource.snapshot()
    guard snapshot.itemIdentifiers.contains(id) else { return }   // an unknown id throws
    snapshot.reconfigureItems([id])
    dataSource.apply(snapshot, animatingDifferences: false)
}
```

Using the whole model as the identifier fits only rows whose content never changes in place:

- With a synthesized `Hashable`, a changed field makes a *different* item. An animated apply deletes the old cell and fades a new one in, and `reconfigureItems([newModel])` does not prevent it (probed on iOS 17.5, 26.5, 27.2).
- With a custom `Hashable` over `id` only, diffable works, but SwiftUI (`ForEach`, `.animation(_:value:)`) and Combine then conclude that the content never changes.

## Which Update Call

| Call | Use for |
|---|---|
| `apply(_:animatingDifferences:)` | structure: insert, delete, move |
| `reconfigureItems` + apply | same row, new content; keeps the cell. The provider must dequeue the same cell type |
| `reloadItems` + apply | the cell *type* changes |
| `applySnapshotUsingReloadData(_:)` | a full reload. Since iOS 15, `animatingDifferences: false` still diffs, so old code that used it as a reload no longer reloads |

Apply on the main thread; the current SDK declares `apply` `@MainActor`.

## Reconfigure Inside an Animated Apply

UIKit allows both in one apply, but it breaks cells that toggle `isHidden` on stack subviews while being configured. Send content as a second apply that never animates:

```swift
let hadContent = dataSource.snapshot().numberOfItems > 0
dataSource.apply(snapshot, animatingDifferences: hadContent)   // structure

var refreshed = snapshot
refreshed.reconfigureItems(refreshed.itemIdentifiers)
dataSource.apply(refreshed, animatingDifferences: false)       // content
```

In one apply, the cell provider runs inside UIKit's animation transaction. Flipping `isHidden` on a `UIStackView` arranged subview there can apply halfway: the view reports hidden and leaves the layout and accessibility tree, while its layer keeps painting. Nothing drives the flag again, so it stays that way.

- **Signature**: visible pixels, no accessibility element. `describe-ui` cannot find a badge you can see. In lldb, `[view isHidden]` is YES while the layer's `hidden` is 0, and the frame is parked at a negative x.
- Fix the apply, not the cell: `performWithoutAnimation` in one `configure` leaves every other cell exposed.
- Unit tests pass on the broken build. Pin it with a UI test that asserts the badge's `accessibilityIdentifier` is visible.

## Focus Halo After Moving to `reconfigureItems`

`reloadData()` cleared the iPad focus association by re-dequeuing the cell; `reconfigureItems` and `reconfigureRows(at:)` keep it. A tapped cell that draws its own selection then also shows a ~3pt accent ring. Set `focusEffect = nil` in the cell's init, unless the list is meant for keyboard navigation.

## Cell Registration

- Create a `CellRegistration` outside the cell provider, as a stored property. Creating it inside crashes on iOS 15+, even if it is lazy.
- One registration per `UIContentConfiguration` type. Mixing types makes UIKit replace the content view on every reuse.
- The handler is retained by its owner: use only its parameters, or `[weak self]`.
- Build the content configuration from scratch in the handler; it runs on a reused cell.
- `UITableView` has no `CellRegistration`. Use `register` + `dequeueReusableCell`, also for collection cell types unknown at compile time.
