# List Composition

Splitting a list into row controllers, and the list behaviors that go wrong regardless of architecture.

## When to Split

Use row controllers when a list has several cell types **and** per-row behavior (async loading, prefetch, selection, load-more). For one cell type with trivial configuration, a plain diffable data source is enough.

| Role | Owns | Knows concrete cell types? |
|---|---|---|
| Row controller | one row: create, configure, load, cancel, select | exactly one |
| `CellController` | type-erased wrapper with a stable id | no |
| Container | diffable data source, forwarding, screen-level loading and error UI | no |

The composer creates row controllers and wraps them ([composer](composer.md)). A new cell type means a new row controller; the container does not change.

## Wrapper

```swift
/// Dispatch manifest. The container forwards ONLY:
///   willDisplay, didEndDisplaying, didSelectRowAt, prefetchRowsAt, cancelPrefetchingForRowsAt
@MainActor
protocol CellControllerDataSource {
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell
}

@MainActor
struct CellController {
    let id: any Hashable & Sendable
    let dataSource: CellControllerDataSource
    let delegate: UITableViewDelegate?
    let prefetching: UITableViewDataSourcePrefetching?

    init(id: any Hashable & Sendable, _ dataSource: CellControllerDataSource) {
        self.id = id
        self.dataSource = dataSource
        self.delegate = dataSource as? UITableViewDelegate
        self.prefetching = dataSource as? UITableViewDataSourcePrefetching
    }
}

extension CellController: nonisolated Equatable {
    nonisolated static func == (lhs: Self, rhs: Self) -> Bool {
        AnyHashable(lhs.id) == AnyHashable(rhs.id)
    }
}

extension CellController: nonisolated Hashable {
    nonisolated func hash(into hasher: inout Hasher) {
        let id = AnyHashable(self.id)   // inlined into combine(), Swift 6.4 rejects it
        hasher.combine(id)
    }
}
```

For `UICollectionView`, use the same shape with `cellForItemAt` and `UICollectionViewDelegate`.

- `id` is the model's stable identifier, never a fresh `UUID()` per update. It must be unique in the whole snapshot: tag it with the row kind when two models can share a backend ID (`user 7`, `order 7`). Keep the existing controller for the same id when it holds UI state or in-flight work.
- The protocol deliberately omits `numberOfRowsInSection`; the snapshot owns row counts.

### Swift 6: `Sendable` and `nonisolated`

A snapshot may hash its identifiers off the main actor, so both generic parameters need `Sendable` and a nonisolated `Hashable`. Your own section and item types hit this too when the module sets `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`:

```
error: main actor-isolated conformance of 'ListSection' to 'Hashable' cannot satisfy
conformance requirement for a 'Sendable' type parameter 'SectionIdentifierType'
```

```swift
private nonisolated enum ListSection: Hashable, Sendable { case main }
```

`Int`, `String`, and `UUID` need nothing.

## Row Controller

```swift
final class AvatarRowController: NSObject, CellControllerDataSource, UITableViewDelegate {
    private let model: AvatarViewModel
    private weak var cell: AvatarCell?

    init(model: AvatarViewModel) { self.model = model }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell: AvatarCell = tableView.dequeueReusableCell()
        self.cell = cell
        cell.nameLabel.text = model.name
        return cell
    }

    func tableView(_ tableView: UITableView, didEndDisplaying cell: UITableViewCell, forRowAt indexPath: IndexPath) {
        cancelWork()
        self.cell = nil
    }
}
```

A row controller never assumes its section or index. Prefetch and display can both start its load, so ignore the second start. For image loads, see [cell-image-loading](cell-image-loading.md).

## Container and the Dispatch Contract

```swift
private lazy var dataSource = UITableViewDiffableDataSource<Int, CellController>(tableView: tableView) {
    tableView, indexPath, controller in
    controller.dataSource.tableView(tableView, cellForRowAt: indexPath)
}

override func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
    dataSource.itemIdentifier(for: indexPath)?.delegate?.tableView?(tableView, didSelectRowAt: indexPath)
}
// one such forwarder per method in the manifest; prefetching also needs tableView.prefetchDataSource = self
```

**A delegate method that the container does not forward is silently never called.** When a row controller needs a new one, add the forwarder to the container and the manifest in the same change.

## Section Controllers

Add one when a section owns headers, its own `NSCollectionLayoutSection`, or state such as expand/collapse (return an empty `cells` array when collapsed; the header stays).

- Section-level calls (header, footer, supplementary views, layout section) go to the section controller, row-level calls to the row controller. Keep a separate manifest for each.
- In a compositional layout, both the layout's section provider and `supplementaryViewProvider` look up `dataSource.sectionIdentifier(for:)` and ask that section. The container never switches on a section index.

## Load More

Append a load-more row only while another page exists; the row owns its loading, error, and retry UI. Expose pagination to UIKit as a value (`items` plus an optional `loadMore` closure) so that the list does not know the paging strategy.

- Trigger from `willDisplay`. That fires once, so also retry while the user keeps dragging: observe `contentOffset` between `willDisplay` and `didEndDisplaying`, guarded by `isDragging`.
- Guard with an in-flight flag; both triggers can fire together.
- Let a tap on the row retry after an error.

## First-Apply Animation Gate

The first apply lands on an empty data source, so every row counts as an insertion and fades in. Gate on what the user has already seen, not on whether there is data now:

```swift
let hadContent = dataSource.snapshot().numberOfItems > 0        // not !viewModel.isEmpty
dataSource.apply(snapshot, animatingDifferences: hadContent)
```

Keep `reconfigureItems` out of that animated apply; see [diffable-data-source](diffable-data-source.md) → "Reconfigure Inside an Animated Apply".

## Content Shows Above a Sticky Header

Check from the inside out in a `.plain` table:

1. **Translucent header** (`withAlphaComponent(0.95)`). Use an opaque color or a `UIVisualEffectView`.
2. **`sectionHeaderTopPadding`** adds ~22pt above every header since iOS 15, and rows show through the gap. Set it to `0`.
3. **Transparent navigation bar** with cells scrolling behind it → [navigation-bar-appearance](navigation-bar-appearance.md).
