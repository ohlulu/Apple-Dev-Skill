# Modular Architecture

The concrete module layout. The principles behind it (dependency direction, when a boundary is worth it) → `clean-architecture` skill.

**First ask whether to split at all.** A solo project or small app without build pain stays in one module. Split for team growth or a concrete symptom.

## Layers

```
App → Features → Workflows → Services → Core
```

| Layer | Contains | May import |
|---|---|---|
| App | scenes, deep links, dependency wiring | everything |
| Features | screens and flows; each ships a thin API module | other features' **API** modules, Workflows, Services, Core |
| Workflows | coordination of several services | Services, Core |
| Services | one domain responsibility each | Core |
| Core | domain-free utilities | nothing |

- **Modules in one layer never import each other's implementation.** A flow across peers moves up one layer.
- Wire everything with constructor injection in App.

**Placing new code**, first match wins: a screen or flow → Features. Coordinates two or more services → Workflows. One domain responsibility → Services. No domain and no dependencies → Core. If nothing matches, stop and rethink the layers; do not start a "Shared" or "Common" module.

## Two Features Need the Same Logic

Move it into its own service, or into a workflow if it spans services. Never copy it, and never import one feature from the other.

## Feature A Shows Feature B's Screen

Put a factory protocol in B's API module, implement it in B, and inject it from App. A imports only the API, so changes inside B do not recompile A.

```swift
public protocol FeatureBScreenFactory {      // the whole FeatureBAPI module is about this big
    func makeSomeScreen() -> UIViewController
}
```

This needs constructor injection and navigation that accepts outside screens. Build those first.

## Migrating a Monolith

Add injection and screen factories first, then extract from the bottom up (Core → Services → Workflows → Features), one module per PR.

- **Count call sites again right before editing.** The number in the plan is usually too low.
- **Search the target module before adding a wrapper**; a second spelling of a concept starts a second migration.
- **If a module moves only by breaking a layering rule, stop and write down why.** Do not switch to another module in the same pass.

### Hiding a Database or SDK Type

Typealias small value types (identifiers) in the facade so that consumers can drop the import one file at a time. Never typealias the main handle (database, session, client): that renames it and hides nothing. Never erase it to `Any`.

## Imports

- Never `@_exported import` from a facade; consumers then depend on a module they do not declare.
- In Swift 6, enable `InternalImportsByDefault` and write `public import` only where the public API needs it. The compiler then catches leaks.
- Remove a declared dependency with its last import. `tuist inspect dependencies` checks both directions.

## Too Many Modules

| Symptom | Fix |
|---|---|
| 5–8 targets for a one-screen feature | add API, testing, or example targets only when something uses them |
| Builds do not run in parallel; one edit rebuilds everything | keep the graph wide and shallow, with stable interfaces at hubs |

## Physical Form

- **Generated project: one module = one project.** Targets inside it are facets of that module (API, implementation, tests, platform variant). A new responsibility is a new project.
- **No generator: local SPM packages**, preferably one package with several targets. Limits: no xcconfig, unreliable SwiftUI previews, and no mergeable libraries.
- Framework targets in a hand-maintained project only when SPM cannot express what the module needs.

## Linkage

Static by default. A dynamic framework costs launch time and keeps every exported symbol, so it can be larger (one dependency: 200 kB dynamic, 15 kB static). Go dynamic only when app and extensions share it **and** a measurement shows a gain; then prefer mergeable libraries: dynamic in Debug, merged in Release.
