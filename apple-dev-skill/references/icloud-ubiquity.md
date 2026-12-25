# iCloud Ubiquity Container

Transport for iCloud Documents (`FileManager.url(forUbiquityContainerIdentifier:)`). Backup format, pointers, and restore safety → [cloud-backup-providers](cloud-backup-providers.md).

The daemon controls every transfer. `startDownloadingUbiquitousItem` is a request, a write into the container is only a local copy, and `fileExists` sees only files that are already on this device.

## Discovery

Use `NSMetadataQuery` with `NSMetadataQueryUbiquitousDocumentsScope` to find remote files. **Run it from a `@MainActor` type**: it needs a run loop, and on the cooperative pool it returns nothing without an error. Your own device hides this, because its files are already local; test on a fresh install.

## Polling: Fresh `URL` Every Time

A `URL` instance caches its resource values. A loop that asks the same instance reads the first answer forever and times out. Rebuild it on every pass, for uploads and downloads:

```swift
let url = URL(fileURLWithPath: staleURL.path)
let values = try url.resourceValues(forKeys: keys)
```

## Downloading a Backup

- **Accept only `.current`.** `.downloaded` means that a local copy exists and may be stale; restoring from it overwrites the user's data with an older backup.
- Request all files at once and poll them together every 2–3 seconds. Waiting for each file in turn prevents the daemon from batching.
- **Time out on lack of progress, not on a deadline.** Keep waiting while files complete; on a stall, request the remaining ones again, then fail.
- Read `ubiquitousItemDownloadingErrorKey` on every pass, so that quota and sign-in errors surface at once. Do not hide request errors with `try?`.
- An evicted file appears as `.name.ext.icloud`. Strip the leading dot and the suffix to get the URL to request.

## Uploading a Backup

**The order is: every bundle file reports uploaded → write the pointer → the pointer reports uploaded → report success and clean up.** The daemon may sync the small pointer first, and another device would then restore a version whose media is not there yet.

- Report progress from `ubiquitousItemIsUploadedKey`, not from the local copy loop, which finishes in milliseconds and leaves the UI at "N/N" for the whole upload.
- Fail when, for ~3 minutes, no file became uploaded and none reports `ubiquitousItemIsUploadingKey`. An active upload resets that clock; one large file is slow, not stuck.
- Give the wait a floor of ~300 seconds, even for one small file such as the pointer. Log each remaining file's flags on failure.
- Throw on `ubiquitousItemUploadingError` immediately.

## Showing the Folder in the Files App

```swift
"NSUbiquitousContainers": [
    "iCloud.com.example.MyApp": [                    // must match the entitlement
        "NSUbiquitousContainerIsDocumentScopePublic": true,
        "NSUbiquitousContainerSupportedFolderLevels": "Any",
        "NSUbiquitousContainerName": "MyApp",
    ],
],
```

The key alone does not create the folder. It appears only after `url(forUbiquityContainerIdentifier:)` has been called **and** a `Documents/` directory exists. Do both at launch when `ubiquityIdentityToken` is not nil, or users who have not backed up never see it. Files may take a while to index it.

Users can rename and delete what they see, so expose documents and backups, never a live database.
