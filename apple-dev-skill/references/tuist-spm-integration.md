# SPM Packages in a Tuist Project

Declare packages in `Project.swift` and let Xcode resolve them:

```swift
let project = Project(
  name: "App",
  packages: [.remote(url: "https://github.com/firebase/firebase-ios-sdk", requirement: .upToNextMajor(from: "12.0.0"))],
  targets: [.target(name: "App", /* … */ dependencies: [.package(product: "FirebaseAnalytics")])]
)
```

Do not use `Tuist/Package.swift` with `.external(name:)` unless the user asks for it. It generates a wrapper target for each product, and for binary packages such as Firebase these produce `'dummy.o' has no symbols` warnings on Xcode 26.4+. Its former benefit, `tuist cache`, is covered by Xcode 26's compilation cache (`enableCaching: true` in `Tuist.swift`), which works with `.remote()`.

Never mix both forms for packages that share dependencies; versions conflict. To migrate, move all packages at once, trash `<App>.xcworkspace/xcshareddata/swiftpm`, and run `tuist clean` and `tuist generate`.
