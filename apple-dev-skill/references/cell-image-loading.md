# Cell Image Loading

The request lifecycle for remote or disk images in reused views. Choosing the resize API → [image-resizing](image-resizing.md); animated images → [animated-image-playback](animated-image-playback.md).

With Kingfisher, Nuke, or SDWebImage, these rules become call-site checks: use the per-image-view API so that a new request replaces the old one, and pass the target size as a processor so that it enters the cache key.

```swift
final class PhotoCell: UICollectionViewCell {
    private var loadTask: Task<Void, Never>?

    func configure(with photo: Photo, loader: ImageLoader, pixelSize: CGSize) {
        loadTask?.cancel()
        if let cached = loader.cachedImage(for: photo.url, pixelSize: pixelSize) {
            imageView.image = cached   // synchronous hit: no placeholder frame, no fade
            return
        }
        imageView.image = nil
        let start = ContinuousClock.now
        loadTask = Task { [weak self] in
            guard let image = try? await loader.image(for: photo.url, pixelSize: pixelSize),
                  let self, !Task.isCancelled else { return }
            self.show(image, fade: ContinuousClock.now - start > .milliseconds(100))
        }
    }
}
```

- **Cancel at the start of every bind.** `didEndDisplaying` and `prepareForReuse` miss `reconfigureItems` and a data refresh that rebinds a visible cell.
- **Cancellation must reach the download.** Otherwise transfers nobody will see queue ahead of the visible ones. A loader that swallows `CancellationError` breaks this silently.
- **Check for cancellation before assigning.** A load that is already finishing still returns its image after `cancel()`. Comparing only the model ID is not enough: the same photo bound again at a new size would get the old, small image. With a callback-based loader, compare the whole cache key.
- **Check the memory cache synchronously.** An async path shows at least one placeholder frame, so even a 100% hit rate flickers on every reload.
- **Fade only slow loads** (~100 ms). Fading every assignment flashes content that was already on screen.
- **Cache key = source + pixel size + anything baked into the pixels** (crop, mask, blur). Consider rounding the width up to a few fixed buckets so that rotation and Dynamic Type hit the same entry.
- **Decode off main.** A `UIImage` built from compressed data decodes at first render, on the main thread, mid-scroll. Downsample with ImageIO, or call `byPreparingForDisplay()` when the size is already right.
