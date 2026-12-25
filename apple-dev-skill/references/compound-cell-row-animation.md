# Compound Cell Row Animation

Animating a row in or out of one collection view cell that holds a vertical stack of rows (settings-style card). Motion defaults → [animation](animation.md).

## Never Rebuild the Cell Inside an Animation

Rebuilding the stack through `reconfigureItems` + `apply(animatingDifferences: true)`, or inside any animation block, creates new rows whose frames animate from zero; `UISwitch` and `UISegmentedControl` visibly distort because their internal subviews animate too. Rebuilding with `animatingDifferences: false` shows no animation at all.

Keep the existing rows and toggle one arranged subview's `isHidden` inside `performBatchUpdates`:

```swift
final class CompoundCardCell: UICollectionViewCell {
    private let stackView = UIStackView()

    func configure(with rows: [UIView]) { /* full rebuild: initial configuration only */ }

    func appendRowHidden(_ row: UIView) {
        for view in [SeparatorView(), row] {
            view.isHidden = true
            view.alpha = 0
            stackView.addArrangedSubview(view)
        }
    }

    func setLastRowHidden(_ hidden: Bool) {   // call inside performBatchUpdates
        guard stackView.arrangedSubviews.count > 2 else { return }   // never hide the only row
        for view in stackView.arrangedSubviews.suffix(2) {
            view.isHidden = hidden
            view.alpha = hidden ? 0 : 1
        }
    }

    func removeHiddenRows() {
        stackView.arrangedSubviews.filter(\.isHidden).forEach { $0.removeFromSuperview() }
    }
}
```

```swift
guard let indexPath = dataSource.indexPath(for: .privacyGroup),
      let cell = collectionView.cellForItem(at: indexPath) as? CompoundCardCell else {
    var snapshot = dataSource.snapshot()          // off screen: a rebuild is safe
    snapshot.reconfigureItems([.privacyGroup])
    dataSource.apply(snapshot, animatingDifferences: false)
    return
}
if shouldShowRow {
    cell.appendRowHidden(makeConditionalRow())
    collectionView.performBatchUpdates { cell.setLastRowHidden(false) }
} else {
    collectionView.performBatchUpdates { cell.setLastRowHidden(true) } completion: { _ in cell.removeHiddenRows() }
}
```

`performBatchUpdates` re-measures the cell and moves the cells below it. `UIView.animate { isHidden = …; invalidateLayout(); layoutIfNeeded() }` does not: the cell keeps its old height. The `invalidateLayout()` form works only when `isHidden` changed before the block.

This toggle is safe because your code drives it again next time. A diffable data source flipping the same flag inside an animated `apply` can strand it; see [diffable-data-source](diffable-data-source.md) → "Reconfigure Inside an Animated Apply".

## When a Switch Controls the Row

- Wait for the switch's own ~0.3s animation before toggling the row; revert at once if the change was rejected.
- The view model's setter must not also trigger a full snapshot apply, or the cell is rebuilt under the running animation.
