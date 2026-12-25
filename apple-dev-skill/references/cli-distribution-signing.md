# Signing `xcodebuild -exportArchive`

With `method=app-store-connect` and `signingStyle=automatic` in `ExportOptions.plist`, the export signs with a **cloud-managed** Apple Distribution certificate. No local certificate or profile is involved, so having none is correct. What it needs is a login:

- **Use an App Store Connect team API key with the Admin role**, passed on both `archive` and `-exportArchive`.
- Without the key flags, xcodebuild uses the Xcode account session. That expires silently, sometimes while Xcode still shows the account, and it exists on one Mac only. Logging in again works until the next expiry.

```bash
AUTH=(-allowProvisioningUpdates
      -authenticationKeyPath "$ASC_PRIVATE_KEY_PATH"     # ~/private_keys/AuthKey_<id>.p8
      -authenticationKeyID "$ASC_KEY_ID"
      -authenticationKeyIssuerID "$ASC_ISSUER_ID")

xcodebuild -workspace App.xcworkspace -scheme App -destination 'generic/platform=iOS' \
  -archivePath /tmp/App.xcarchive "${AUTH[@]}" clean archive
xcodebuild -exportArchive -archivePath /tmp/App.xcarchive \
  -exportOptionsPlist ExportOptions.plist -exportPath /tmp/AppExport "${AUTH[@]}"
```

| Error | Cause and fix |
|---|---|
| `Failed to Use Accounts`, `Failed to find an account with App Store Connect access` | no key flags, and the Xcode session is gone. Add the flags |
| `Cloud signing permission error`, then `No signing certificate "iOS Distribution" found` | the key's role is below Admin. The second line misleads: do not create a certificate. Roles cannot be edited; make a new Admin key |
| `Your account already has an Apple Development signing certificate for this machine` | fresh CI runners create a development certificate each time until the limit. Import a stored `.p12`, or sign manually there |

- This covers the export only. The archive step still signs with an Apple Development identity.
- `method` defaults to `debugging`, so set it. The export only writes files; add `destination=upload` to upload directly.
- The `asc` CLI reads the same variable names. If they hold a lower-role key on the release machine, the export fails with the second error.
- Only the `.p8` is secret, and Apple does not keep a copy. Use the Admin key only for releases.
- Confirm with `/usr/libexec/PlistBuddy -c Print /tmp/AppExport/DistributionSummary.plist`: `type = Cloud Managed Apple Distribution` (verified on Xcode 26, 2026-09-09).
