# Cloud Backup Providers

Backup and restore over Google Drive, Dropbox, or iCloud. iCloud transport → [icloud-ubiquity](icloud-ubiquity.md).

## Store Backups Where the User Can See Them

Use `drive.file` with a folder in My Drive, Dropbox's app folder, and a public iCloud container; not Drive's hidden `appDataFolder`. When a restore fails, a visible file is the user's only way out. The user owns the folder: find or create it each session, and expect files to be moved or deleted.

## Publishing a Backup

1. Write everything under `backups/<versionId>/`.
2. **Last**, replace `CURRENT.json` to point at it. On iCloud, first wait until every file is really uploaded ([icloud-ubiquity](icloud-ubiquity.md) → "Uploading a Backup").

A reader therefore sees the old complete version or the new one. `versionId` is a UTC timestamp with **milliseconds**, fixed width; with seconds, two quick backups overwrite each other. Strings compare in time order.

The backup is done when the pointer commits. Dismiss progress UI on an explicit "finished" event, not on a value of `1.0` that the pipeline may never send, and ignore progress callbacks that arrive after the state is idle.

Clean up old versions after the commit, awaited but limited to ~15 seconds. Cleanup must never delay completion, and a detached task could race with the next backup.

### A Format That Old Apps Cannot Read

Shipped readers restore whatever `CURRENT.json` names, and a version check added today does not exist in them. When a bundle needs a newer reader:

- Commit it to a new pointer (`CURRENT2.json`). `CURRENT.json` only ever names bundles that the oldest shipped reader can restore.
- New readers check all pointers and take the highest `versionId`.
- Cleanup, and any listing of unfinished versions, treats the target of **every** pointer as committed.
- A bundle that does not use the new feature keeps the old schema and pointer.
- Still reject `schemaVersion > supported` before downloading.

### Moving the Storage Location

Migrate during restore, before resolving the pointer; never during backup, which already writes to the new place. Skip it if the new location has a pointer, copy the pointer last, leave the old data alone, and log a failure without stopping the restore.

For Drive's hidden folder, request `drive.appdata` together with `drive.file` for as long as old backups may exist, and list the old side with `spaces=appDataFolder` and the new one with `spaces=drive`. Without the old scope those backups silently disappear from restore.

## Restoring

A bundle is untrusted input.

- Reject any manifest filename that is not a plain basename; `../` would write outside the media directory.
- Decide what to skip on resume by SHA-256, not by size.
- **Close the live database connections before replacing the SQLite file**, and make repositories and observers resolve again afterwards. Open handles keep using the deleted file ("vnode unlinked while in use").
- Hold the app's write lock during the swap, and swap database and media together. After a crash in the middle, the next launch must finish or roll back; never leave a mix.

## Requests

- **A new OAuth scope is not added to an existing token.** Refreshing returns the old scopes, and the API answers 403 with `insufficientScopes`. In the shared response validator, delete the access **and** refresh tokens and route to "Reconnect", which runs full consent.
- **Turn `URLCache` off for transfers** (`ephemeral`, `urlCache = nil`, `.reloadIgnoringLocalAndRemoteCacheData`). CFNetwork caches POST downloads such as Dropbox `files/download`, and replaying one fails with `-1005`: the first fetch of a URL works, and every repeat fails with `cache_hit=true` in the task summary.
- **Retry a read-only POST (a download) once on `.networkConnectionLost`.** URLSession retries only idempotent requests by itself. Do not resend one that creates something; it may have succeeded. If the retry fails too, send the same request with `curl` to tell a client problem from a server one.
- `upload(for:from:)` rejects a request that also has `httpBody`.

## Showing What Restore Would Give

Show live remote state per provider (`unknown / checking / none / unreachable / found`), not this device's last backup; another device may have replaced it.

- **An empty listing is not always "none".** Drive and Dropbox listings are authoritative. A local iCloud directory may lag, so say "not detected", keep Restore enabled, and keep a known `.found`. Express this as a provider property (`listIsAuthoritative`).
- **Never replace a known result with "checking"** while refreshing.
- Cache the last `.found` for display and seed the screen from it. Overwrite it on a new result; clear it on disconnect or an authoritative empty listing; keep it on failure. Restore never reads this cache.
- Allow one refresh per provider at a time and merge calls within ~10 seconds. Give each a generation token that disconnect, account change, backup, and restore increment; a refresh with an old token discards its result **and does not start the merge window**.

### Contents Manifest

To show counts before a restore, upload a small `manifest.json` after the data:

- Count from the uploaded snapshot file, not the live store, which keeps changing.
- A manifest failure never fails the backup. If none was uploaded, delete the remote one; a stale manifest is worse than none.
- Readers treat a missing, corrupt, or newer manifest as absent.
