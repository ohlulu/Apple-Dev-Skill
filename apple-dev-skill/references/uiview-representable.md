# UIViewRepresentable

SwiftUI calls `updateUIView` often and unpredictably. Two rules prevent most bugs:

1. **UIKit → SwiftUI: defer.** A delegate callback that writes state during a render pass triggers "Modifying state during view update". Send it through `Task { }` from the main actor.
2. **SwiftUI → UIKit: change only what differs.** Resetting everything fires delegate callbacks, which write state, which calls `updateUIView` again: an endless loop.

```swift
struct MyMapView: UIViewRepresentable {
    var pins: [Pin]
    var region: MKCoordinateRegion
    var cameraGeneration: Int
    var onUserMovedMap: (MKCoordinateRegion) -> Void

    func updateUIView(_ map: MKMapView, context: Context) {
        let coordinator = context.coordinator
        coordinator.onUserMovedMap = onUserMovedMap        // refresh, or it calls the first render's closure
        coordinator.syncAnnotations(on: map, new: pins)    // add and remove the difference only
        if coordinator.appliedGeneration != cameraGeneration {
            coordinator.appliedGeneration = cameraGeneration
            coordinator.pendingProgrammaticChanges += 1
            map.setRegion(region, animated: true)
        }
    }

    final class Coordinator: NSObject, MKMapViewDelegate {
        var onUserMovedMap: ((MKCoordinateRegion) -> Void)?
        var appliedGeneration = -1
        var pendingProgrammaticChanges = 0

        func mapView(_ map: MKMapView, regionDidChangeAnimated animated: Bool) {
            if pendingProgrammaticChanges > 0 { pendingProgrammaticChanges -= 1; return }
            let region = map.region
            Task { [weak self] in self?.onUserMovedMap?(region) }
        }
    }
}
```

- **Do not keep `parent` in the coordinator.** It is a copy from `makeCoordinator` and goes stale. Store the individual callbacks and refresh them.
- **Programmatic and user changes share a callback** (`MKMapView`, `UIScrollView`). Count the programmatic ones, as above, or your own camera fit counts as user interaction. Do not do this for `UITextView`: `textViewDidChange` fires only for user edits, so the counter would swallow the next one.
- **Many complex markers stutter while panning.** With ten or more visible elements that have shadows, images, and badges, render each once to a `UIImage` and set it on the recycled annotation view. Cache by content. Check that the view still represents the same item before assigning an async result.
