# iOS Onboarding

## Quick start

Choose the narrowest path that matches the request:

- **Plan or review an onboarding flow**: read `anti-patterns.md` first, then `framework.md`.
- **Write or tighten onboarding copy**: read `copy.md`.
- **Handle iOS permissions in onboarding**: read `permission-priming.md`.
- **Implement onboarding-specific behavior**: read `ios-differences.md`.

Always decide whether the app should have a questionnaire flow at all. Many iOS apps are better served by a short welcome screen, an excellent empty state, or immediate product use.

## Workflow

1. Inspect the app before proposing screens.
   - Read the project agent instructions (AGENTS.md or equivalent), README, App Store copy, and any existing onboarding or paywall code.
   - Inspect the app entry point, first-launch gating, and the first real user action.
   - Inspect `Info.plist`, entitlements, and permission request sites in code.
2. Decide whether questionnaire onboarding is appropriate.
   - Prefer immediate use when the app's value is obvious within one action.
   - Prefer a questionnaire only when answers materially personalize the next experience.
3. Define the transformation and first value.
   - State the user's **before**, **after**, and **aha moment** in plain language.
   - Identify the smallest version of the core loop that can run inside onboarding.
4. Propose the leanest screen sequence that earns its keep.
   - Default to 4-8 screens, not a fixed funnel.
   - Explain why each screen exists and why any screen was skipped.
5. Draft copy that sounds human.
   - Keep headlines short and specific.
   - Make every question answerable in the user's own words.
   - Make every CTA describe the next action.
6. Implement only the onboarding-specific pieces.
   - Add first-launch gating, permission timing, and first-value demo behavior.

## Core rules

- Optimize for user clarity and speed to value, not screen count.
- Ask only questions that change the next screen, the demo, or later product behavior.
- Show real value before asking for sign-in, tracking, or payment whenever possible.
- Ask for permissions in context, as late as possible, and only when the benefit is obvious.
- Use real app models or high-fidelity sample data for onboarding demos.
- Keep onboarding skippable, restartable, testable, and accessible.
- Refuse manipulative patterns even if they might increase short-term conversion.

## Deliverables

When planning or reviewing, produce:

1. A one-paragraph transformation summary.
2. A recommended screen sequence with rationale and skip decisions.
3. Draft copy for each included screen.
4. iOS-specific implementation notes only where onboarding differs from ordinary SwiftUI work.
5. A short anti-pattern audit.

## Related references

- [../review/overview.md](../review/overview.md) when the task becomes an App Store readiness audit rather than onboarding design.
- [../growth/overview.md](../growth/overview.md) for post-launch funnel analysis and organic growth experiments.
