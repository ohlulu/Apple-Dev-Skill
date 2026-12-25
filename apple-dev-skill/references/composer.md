# Screen Composition

Use a composer (a factory that builds one screen and wires its loaders, callbacks, and navigation) when a screen has several collaborators or callback wiring. For one dependency, call the initializer.

- The composer picks initializers and wires closures. It does not assemble subviews, map models, or start loading; loading waits for the lifecycle or the user.
- The controller it returns is ready to display.
- Navigation enters as a closure (`selection: (FeedImage) -> Void`). The controller reports the event; the caller decides whether to push or present.

## Navigation Closures Carry Data Out

A closure that takes two or more callbacks nests the wiring. Collapse them into one result:

```swift
enum AddFieldResult {
    case selected(definitionId: Int64)
    case customCreated(definition: FieldDefinition, initialValue: String)
    case definitionDeleted(id: Int64)
}

var onAddField: ((_ definitions: [FieldDefinition], _ onResult: @escaping (AddFieldResult) -> Void) -> Void)?
```

A single callback parameter is fine.

## Bootstrap Must Be Idempotent

In a master-detail app, the detail controller is rebuilt on every selection while its view model or store lives for the session. Whatever the controller calls on appearance therefore runs once per *visit*. It may seed missing state and must never reset existing state:

```swift
func setProviders(_ providers: [Provider: Store]) {
  self.providers = providers
  for provider in providers.keys where states[provider] == nil {
    states[provider] = loadPersistedState(for: provider)
  }
}
```

The sign is a loading state every time the user comes back. Unit tests build the shared object once and miss it, so call the bootstrap twice in one.
