# Photo Picker

Library: `PHPickerViewController`, no permission needed. Camera: `UIImagePickerController(.camera)`. Never use `UIImagePickerController(.photoLibrary)`: it is deprecated and starts a new picker process on every presentation, ~3.7s to appear against ~1s warm for PHPicker (simulator).

- `loadObject`'s completion runs on a background queue.
- **A failed load is not "no image".** Loading fails when, for example, an iCloud original is not downloaded. If the callback uses `nil` for "user removed the image", forwarding a failure as `nil` wipes the existing one. Keep the current image, and reserve removal for the explicit action.
- Empty `results` means that the user cancelled: dismiss and send nothing.
