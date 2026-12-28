---
name: verification
description: "Prove behavior at a real boundary: verify a change, reproduce a bug, smoke-test a UI or CLI, run an app, or create a repo's verify-app skill."
---

# Verification

A build or unit test is not proof of user-visible behavior.

1. **State the claim** and the narrowest real boundary that can prove it.
2. **Preflight.** Follow the project's run and testing instructions. Confirm the exact worktree, build, server, simulator and data target. Documented setup you already have permission for needs no second ask. **Ask before touching production or shared data**, or anything destructive on a target you have not verified. An app that is not running is a setup problem, not a reason to skip.
3. **Drive the real surface** (UI, CLI, API or library interface) as a user would. Never set internal state in place of the journey.
4. **Observe** the action and the result, and read side effects back when they matter.
5. **Keep proof:** the narrowest automated test for the regression risk.
6. **Clean up** only processes you started and disposable state you may remove.
7. **Report** the surface, evidence, commands and what is unverified.

Re-run affected proof after the last code change. Compilation, static reading or another agent's report is not runtime proof.

## Writing a verify skill for a repository

When asked for one, write `.agents/skills/verify-<app>/SKILL.md` for an agent that has never seen the app. Learn from the code; ask only what you cannot observe. Fix or report a broken base first. Use existing harnesses before generic ones (`agent-browser` for web, tmux for a terminal app). Sections:

- **Launch:** exact command from an empty data directory, how to tell it is usable, how to stop it.
- **Doctor:** one read-only check: running, right build, port ours, sign-in valid.
- **Drive:** real selectors and commands from this repository.
- **Evidence:** what to capture and where. Check what a dry-run actually skips.
- **Cleanup:** kill what you started, never by process name. Proof survives.

Say whether two instances can run side by side. Add `features/README.md` and one file for each of 3 to 5 main features: `Sub-features`, `How to get to it (user POV)`, `Driving it with <harness>`, `Gotchas`. Never weaken a journey to make it pass.

Run it once end to end, including cleanup, and confirm the evidence is still there.

*The verify-skill section is adapted from [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT; see [LICENSE-pstack.txt](LICENSE-pstack.txt)).*
