# Build Phase Scripts

Start every script with `set -euo pipefail`. A missing tool fails the build when its result is needed to ship (dSYM upload) and only warns when it is advisory (SwiftLint).

Script sandboxing (`ENABLE_USER_SCRIPT_SANDBOXING`) blocks paths that are not declared as inputs or outputs. Xcode recommends `YES`; Tuist's default is `NO` (4.215). If a script needs undeclared paths, turn it off only in that project.

## Format in a Pre-Commit Hook, Not in the Build

In a build phase, `archive` reformats the repo and leaves uncommitted changes after a release.

```bash
#!/usr/bin/env bash
# scripts/hooks/pre-commit
set -euo pipefail
git diff --cached --quiet --diff-filter=d -- '*.swift' && exit 0
command -v swiftformat >/dev/null || { echo "error: brew install swiftformat" >&2; exit 1; }
git diff --cached --diff-filter=d --name-only -z -- '*.swift' | while IFS= read -r -d '' file; do
  swiftformat --quiet "$file"
  git add -- "$file"
done
```

Link it from the Makefile's `install` target: `ln -sf ../../scripts/hooks/pre-commit .git/hooks/pre-commit`. The hook stages whole files, so a partially staged file is committed in full. Use a plain `git commit`; a pathspec commit (`git commit -- <files>`) discards the hook's `git add` and leaves phantom diffs.

## Crashlytics dSYM Upload

- **`--build-phase` mode uploads only the app's own dSYM.** Every dynamic framework has its own, and they stay missing. Pass the whole folder.
- `-gsp` and `-p ios` are metadata. Without them the upload succeeds, and the console shows an unknown version or the wrong platform.
- Re-check the tool's path after an SDK update.

```swift
.post(
  script: """
  set -euo pipefail
  if [ "$ACTION" != "install" ]; then exit 0; fi          # archive only
  if [ "${DEBUG_INFORMATION_FORMAT}" != "dwarf-with-dsym" ]; then exit 0; fi
  # Firebase 12.x, verified 2026-07 with upload-symbols 3.21
  SCRIPT=$(find "${BUILD_DIR%Build/*}" -path "*/Crashlytics/upload-symbols" -type f | head -1)
  if [ -z "${SCRIPT}" ]; then
    echo "error: upload-symbols not found; this archive's crashes could not be symbolicated" >&2
    exit 1
  fi
  "${SCRIPT}" -gsp "${SRCROOT}/Resources/GoogleService-Info.plist" -p ios -- "${DWARF_DSYM_FOLDER_PATH}"
  """,
  name: "Upload dSYMs",
  inputPaths: ["${DWARF_DSYM_FOLDER_PATH}"],
  basedOnDependencyAnalysis: false
)
```

After the first archive, confirm in the console that the build's version is shown and that the frameworks' UUIDs are present, not only the app's.

**Debug crashes cannot be symbolicated**, because Debug builds have no dSYM by default. Turn collection off there: set `FirebaseCrashlyticsCollectionEnabled` to `$(FIREBASE_CRASHLYTICS_COLLECTION_ENABLED)` in Info.plist, and `NO` / `YES` per configuration in xcconfig. The string value works. A value once set with `setCrashlyticsCollectionEnabled(_:)` persists and wins over Info.plist.
