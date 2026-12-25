# File Structure for UIKit Subclasses

The same layout applies to view controllers, views, and cells:

```swift
final class ProfileViewController: UIViewController, UITableViewDelegate {   // all conformances here

    // Properties: public → internal → private
    lazy var titleLabel: UILabel = {
        let label = UILabel()
        label.font = .systemFont(ofSize: 16)
        return label
    }()

    private let viewModel: ProfileViewModel

    // MARK: - Lifecycle      (inits, viewDidLoad, layoutSubviews, prepareForReuse)
}

// MARK: - UITableViewDelegate
extension ProfileViewController { }          // one extension per protocol, no conformance restated

// MARK: - Actions
private extension ProfileViewController { }  // every @objc method

// MARK: - Layout
private extension ProfileViewController {    // always last in the file
    func setupUI() { }                       // addSubview and constraints together
}
```

- UI properties are `internal` by default and use the simplest form: `lazy var row = SummaryRow(label: …)` when one expression is enough, a closure only for several statements.
- No `[weak self]` in `lazy var` closures; they run once and are not retained.
- Order members by access level inside each extension too, but keep a method next to its private helper when they belong together.
- Cells lay out against `contentView`, and the caller or row controller owns data binding.
