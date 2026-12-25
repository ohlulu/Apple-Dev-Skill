# Makefile

Copy [Makefile.template](Makefile.template), with [device-udid.sh](device-udid.sh) and [xcode-close.applescript](xcode-close.applescript) in `scripts/`. The template carries the working recipes and the reasons beside them; this file covers the choices and the traps to know when changing it.

## Choices to Make

| Choice | Default | Change it when |
|---|---|---|
| Target | simulator, pinned by name **and** OS. **Ask the user which one** (`xcrun simctl list devices available`) | a binary dependency has only a device slice. Write the reason in the header |
| DerivedData | project-local | cold builds take 10+ minutes; then share the IDE's (below) |
| Version source | `Version.xcconfig` | the version lives in `Project.swift` |
| Tuist targets | `install`, `generate`, `open` | no generator: delete them |
| Xcode pin | `.xcode-version` | never skip it silently; `SKIP_XCODE_CHECK=1` is the deliberate override |

**Sharing DerivedData with the IDE** makes CLI flags part of the contract: `-skipMacroValidation` or `CODE_SIGNING_ALLOWED=NO` changes the build settings, so each switch between CLI and IDE rebuilds everything. Drop those flags and the `warnings` target, and drop `-derivedDataPath` from the build **and** from the `-showBuildSettings` query, or `run` installs a stale app. The two builds also wait on one lock.

## Recipe or Script

Move a recipe to `scripts/` when it passes ~10 lines, needs a loop or function, contains AppleScript, or CI runs it too. Prefer a parameter to a new target (`make test ONLY=AppTests/LoginTests`), and describe it in the `##` line, which is all `make help` prints.

Comments state a constraint or a failure mode. No banners, history, or restated code.

## Simulator

- Never use `booted`. It picks whatever is running, perhaps another project's iPhone for an iPad-only app. Resolve the UDID and wait with `simctl bootstatus -b`; plain `boot` returns too early, and the install sometimes fails.
- Matching must be exact and unique: within the pinned OS section, on the prefix `<name> (`. A substring also matches `iPad mini (A17 Pro) L10n`, and `head -1` picks one of two duplicates silently.
- A worktree pins its own simulator in the gitignored `Makefile.local`. Prefer that to creating one per checkout, which loses per-device state and drifts to the newest OS.

## Physical Device

- Read devices from `devicectl list devices --json-output`, never from `xctrace list devices` text, which mixes in offline devices and Macs.
- **Fail closed.** The caller installs and terminates apps on whatever it gets. An explicit `DEVICE_UDID` must be reachable; without one, exactly one connected device is accepted. Otherwise list the candidates and exit 1. Never prompt; that hangs agents and CI.
- Build with `-destination id=<UDID>` for what you install, and `generic/platform=iOS` for a compile check. Their settings differ.
- `xc` puts its destination in single quotes, so a UDID resolved in the shell must go through a sub-make.
- App arguments go after `--` in `devicectl process launch`.
- `-allowProvisioningUpdates` refreshes profiles but does not register a new device; that needs `-allowProvisioningDeviceRegistration` as well.

## Run

- Read the app path from `-showBuildSettings -json` with the build's **own** destination, DerivedData, and configuration. Select the one entry that is an application for the right platform; frameworks, extensions, and watch apps are listed too, often first.
- Read the bundle ID from the built `Info.plist`.
- Never pass `CODE_SIGNING_ALLOWED=NO` → [xcodebuild-error-detection](xcodebuild-error-detection.md), which also explains the result checks in `xc`.
- `CONSOLE=1` uses `--console-pty` to stream `print()`. `--stdout=<file>` buffers it until exit.
- `LPROJ=<id>` launches once in that language without changing the stored one. An unknown id falls back silently, so the template checks it.

**Landscape-only apps can look sideways to the user while screenshots look right.** Simulator stores the window's rotation separately from the device's, and tools such as `sim-use` rotate only the device. Read it with `defaults export com.apple.iphonesimulator - | plutil -extract "DevicePreferences.$UDID.SimulatorWindowOrientation" raw -o - -`. A landscape-right interface needs `LandscapeLeft`; if it differs, choose Device ▸ Orientation ▸ Landscape Left in that window.

## Warnings

With project-local DerivedData, an incremental CLI build can show 0 warnings while Xcode shows dozens. `make warnings` does a clean build in the IDE's folder, found by the `WorkspacePath` in each `info.plist`. A name glob may pick another checkout. Without the success check, a failed build would report "0 warnings".

## Editing the Template

- Delete with `trash` and guard each path with `[ -d … ]`. Never `rm -rf $(VAR)`.
- List every target in `.PHONY`; a file with the same name otherwise disables it silently.
- `help` skips a target when its `##` line is separated from it by anything but `#` comments.
- Close the project's Xcode window before regenerating, matched by path. A title prefix also closes `MyAppTweak`.
