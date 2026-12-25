# Image Resizing

| Source and purpose | Use |
|---|---|
| Large file on disk or `Data` (photos, imports) | `CGImageSourceCreateThumbnailAtIndex`: never decodes the full image. A 12,000 px photo costs ~24 MB instead of ~220 MB |
| `UIImage` already in memory, for display or upload | `UIGraphicsImageRenderer` |
| Many in-memory photos, off main | `await image.byPreparingThumbnail(ofSize:)` |
| Template icon | `UIGraphicsImageRenderer`, then `.withRenderingMode(.alwaysTemplate)` |

Avoid Core Image (`CILanczosScaleTransform`) for plain scaling; it is about 15× slower.

## Points or Pixels

- **`UIGraphicsImageRenderer`** takes points and multiplies by the screen scale: 100 pt gives 300 px on a 3× device, in the exported JPEG too. For an upload with an exact pixel size, set `format.scale = 1`, or the same code produces different files on different devices.
- **`preparingThumbnail(of:)`** takes points at the *source image's* scale and keeps the aspect ratio by covering the requested size: a square 3× image asked for 200×100 came back as 600×600 px (iOS 17.5, 26.5, 27.2). On iOS 17.5 the result's `size` still said 200×100, so read `cgImage` for the real dimensions.
- **`kCGImageSourceThumbnailMaxPixelSize`** is pixels, for the longer side.

```swift
func downsample(fileURL: URL, maxPixelSize: CGFloat) -> UIImage? {
    let options: [CFString: Any] = [
        kCGImageSourceShouldCacheImmediately: true,          // decode here, not at first render
        kCGImageSourceCreateThumbnailFromImageAlways: true,
        kCGImageSourceCreateThumbnailWithTransform: true,    // apply EXIF orientation
        kCGImageSourceThumbnailMaxPixelSize: maxPixelSize,
    ]
    guard let source = CGImageSourceCreateWithURL(fileURL as CFURL, nil),
          let cgImage = CGImageSourceCreateThumbnailAtIndex(source, 0, options as CFDictionary)
    else { return nil }
    return UIImage(cgImage: cgImage)
}
```
