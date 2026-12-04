# App Store Connect CLI (`asc`)

Load the relevant reference for the task. Pre-submission audit lives in [../review/overview.md](../review/overview.md); signing/archive/upload mechanics in [../release/overview.md](../release/overview.md); screenshot creative in [../screenshots/overview.md](../screenshots/overview.md).

## Preconditions

- Auth: `asc auth login` or `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_PRIVATE_KEY_PATH` env vars (CI: `--bypass-keychain`); check with `asc auth status --validate` / `asc auth doctor`
- Prefer `ASC_APP_ID` or pass `--app` explicitly
- Always verify flags with `asc <cmd> --help` before running; flags change between versions (`asc docs list` / `asc docs show <guide>` has embedded guides)
- Destructive operations need `--confirm`; use `--paginate` for complete lists; `--output json` for machine steps
- Timeouts: `ASC_TIMEOUT`, `ASC_UPLOAD_TIMEOUT`

## Routing

| Task | Reference |
|------|-----------|
| Upload build, TestFlight, App Store release | [references/release-flow.md](release-flow.md) |
| Submission, review monitoring, encryption/content rights | [references/submission.md](submission.md) |
| Capture, frame, upload screenshots | [references/screenshots.md](screenshots.md) |
| Name, description, keywords, localizations | [references/metadata.md](metadata.md) |
| TestFlight groups and testers | [references/testflight.md](testflight.md) |
| What's New / release notes (incl. from git) | [references/release-notes.md](release-notes.md) |
| Territory pricing, PPP, IAP pricing | [references/pricing.md](pricing.md) |
| Certificates, profiles, bundle IDs, capabilities | [references/signing.md](signing.md) |
| Keyword audit | [references/aso-audit.md](aso-audit.md) |

## ID resolution

```bash
asc apps list --bundle-id "com.example.app"                  # App ID
asc builds info --app "APP_ID" --latest --platform IOS       # Build ID
asc versions list --app "APP_ID"                             # Version ID
asc testflight groups list --app "APP_ID"                    # Group IDs
```

`asc builds upload` only prepares an upload; use `asc publish` for end-to-end flows.
