# Apple Release & Distribution

## Diagnosing Signing and Notarization Failures

Inspect the artifact first (the `.app` or exported bundle; main binary is in `Contents/MacOS/`):

```bash
codesign -dvvv --entitlements :- <app-or-binary>
spctl -a -vv <app-or-binary>      # Gatekeeper
plutil -p <Info.plist or entitlements>
```

Classify: unsigned/ad hoc, wrong identity, entitlement mismatch, Hardened Runtime, App Sandbox, nested code signature, or a distribution prerequisite. Give the minimum fix, and separate local-debug problems from distribution-only ones.

- Never invent entitlements. If the cause is a build setting or provisioning profile, say so.
- Notarization is not required for local debug runs.
- If you lack the exported artifact and are inferring from project settings, say so.

## References

### `signing.md`

Certificates, provisioning profiles, automatic vs manual signing, entitlements, Hardened Runtime, embedded-binary signing order, CI keychain, common signing errors.

### `distribution.md`

App Store Connect/TestFlight upload, xcodebuild archive and exportArchive, notarytool, Developer ID, DMG/pkg, Sparkle, Fastlane match, GitHub Actions (macOS), API key auth, Xcode Cloud.

### `submission.md`

Submission mechanics: icon and screenshot specs, metadata fields, review-notes gotchas (demo accounts, background modes, extensions, IAP, IPv6), expedited review requests. For the pre-submission audit, privacy manifests, and rejection fixes use [../review/overview.md](../review/overview.md).
