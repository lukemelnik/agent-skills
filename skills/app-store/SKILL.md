---
name: app-store
description: >-
  End-to-end Apple app release and App Store lifecycle for iOS and macOS:
  App Store Connect CLI (`asc`) operations, code signing/notarization/archiving,
  pre-submission App Review audits, ASO screenshot production, ethical iOS
  onboarding flows, and organic-first growth experiments. Paid ads and Apple
  Search Ads are last-resort and approval-gated.
---

# App Store & Apple Release

Load only the reference area that matches the task. Do not load the whole bundle up front.

## Routing

| Task | Start here |
| --- | --- |
| App Store Connect CLI (`asc`): upload builds, TestFlight, metadata, localizations, pricing, release notes from git, ASO keyword audits | [references/asc/overview.md](references/asc/overview.md) |
| Code signing, entitlements, Hardened Runtime, notarization, `xcodebuild archive`/`exportArchive`, DMG/pkg, Sparkle, CI upload | [references/release/overview.md](references/release/overview.md) |
| Pre-submission App Store Review rejection audit (PASS/FAIL/WARNING checklist) | [references/review/overview.md](references/review/overview.md) |
| App Store screenshot creative pipeline (benefit discovery, simulator capture, AI portrait panels, normalize to `1290x2796`, QA) | [references/screenshots/overview.md](references/screenshots/overview.md) |
| Ethical iOS onboarding flows, questionnaires, copy, permission priming, paywall-adjacent onboarding | [references/onboarding/overview.md](references/onboarding/overview.md) |
| Post-launch organic growth strategy, App Store Connect funnel diagnosis, single-variable experiments | [references/growth/overview.md](references/growth/overview.md) |

## Hard Guardrails

- **Organic-first growth:** Never create, configure, launch, draft, bid, budget, or optimize Apple Search Ads or other paid ads unless the user explicitly asks for ads.
- **Honest reviews & metrics:** Never buy, fake, gate, or manipulate reviews; ask only after successful user outcomes. Never invent analytics metrics; label assumptions clearly.
- **Ethical onboarding:** Optimize for speed to value, show real value before sign-in/payment, ask for permissions in context as late as possible, and refuse manipulative patterns.
- **Strict screenshot fidelity:** Real simulator screenshots are the source of truth; marketing polish around the UI is fine, hallucinated or altered app UI is not.
- **Exact signing & CLI verification:** Never invent entitlements. Always verify `asc <cmd> --help` before running unfamiliar commands; destructive `asc` commands require `--confirm`.

## Bundled Scripts & Assets

- `scripts/collect_release_changes.sh` — collect git commit/file history since last tag for What's New release notes.
- `scripts/compose.py`, `scripts/generate_frame.py`, `scripts/slice_panoramic.py`, `assets/device_frame.png` — screenshot framing/composition helpers.
