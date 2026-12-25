# Did the xcodebuild Run Pass?

The exit code is not enough. An incremental build can exit 0 after a compile error when an old product exists, and a run that stops before compiling (missing scheme, bad destination) prints no failure line.

**Green means all of these:** exit code 0, the success marker present, no failure marker, and for tests no crash marker.

```bash
LOG="${TMPDIR:-/tmp/}$(basename "$PWD")-test.log"      # per checkout, or parallel worktrees overwrite each other
CRASH='Restarting after unexpected exit|Crashed:|due to (signal )?(SIGABRT|SIGSEGV)|terminated due to'

set -o pipefail
xcodebuild test ... 2>&1 | tee "$LOG" | { grep --line-buffered -E 'error: |\*\* ' || true; }
STATUS=$?
if [ $STATUS -ne 0 ] || grep -qE "$CRASH" "$LOG" \
   || grep -qF '** TEST FAILED **' "$LOG" || ! grep -qF '** TEST SUCCEEDED **' "$LOG"; then
  echo "FAILED, see $LOG"; exit 1
fi
```

- **A crash is easy to miss.** Filtering for `error:` or `failed` does not show it. In the log, test X starts, then test Y starts, with no result for X; do not trust passes after that point.
- **Keep the patterns narrow.** A bare `SIGABRT` matches Crashlytics' startup message on every green run, and `error:` without the space matches Objective-C selectors such as `patternForKey:error:`. Grep a passing log before widening one.
- Avoid `xcbeautify --quieter`; it drops an error together with a warning from the same task.
- All wrapper scripts share this logic. [Makefile.template](Makefile.template) has it in the `xc` macro.

## `CODE_SIGNING_ALLOWED=NO` Breaks the Keychain

Use it only for compile checks, never for a build or test that is installed. It skips the signing phase, and the simulator then rejects every Keychain call with `-34018`: a stored session reads as nil, and saving fails silently, which looks like a login bug. Simulator signing needs no account, so the flag gains nothing.

To check a build: `codesign -dvvv App.app` shows `flags=0x20002(adhoc,linker-signed)` with the flag and `0x2(adhoc)` without. Entitlements are empty either way.

The flag also changes the build settings. Scripts that share DerivedData must all use it or all omit it, or every switch rebuilds everything.
