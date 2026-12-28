---
name: personal-mac-app
description: "Start or extend a personal macOS tool for the owner's own Macs (menu-bar utilities replacing commercial apps): project, build/install/update, cross-Mac sync, AGENTS.md, issue backlog."
---

# Personal Mac App

A personal tool is not a product: no App Store, no onboarding. It replaces only the parts of a commercial app the owner actually uses.

## Copy, don't restate

The newest tool listed in `tool-repos.json` in the dotfiles repository is the reference implementation. Copy its `project.yml`, `Makefile`, `.gitignore`, `AGENTS.md` layout and composition-root structure, and change only names. A better way goes into the tools that need it; change this skill only when the pattern changes. Never paste file contents or signing values into this skill.

## The pattern

- **Own repository**, private on GitHub, default branch `main`. Registered in `tool-repos.json` so `dotfiles sync` installs and updates it on every Mac.
- **XcodeGen** `project.yml`; the generated `.xcodeproj` is gitignored and never edited.
- **Makefile** with `generate build install run update test`. `install` copies the Debug build to `/Applications/<App>.app` (one copy for macOS to launch, list and start at login) and re-registers it with LaunchServices. `update` is `git pull --ff-only` then `run`.
- **Signing**: manual, Apple Development identity and the owner's team, identical across tools. Permissions (Accessibility, Screen Recording, Full Disk Access) are tied to bundle ID and signing identity; an ad-hoc build loses them on every rebuild. Only the owner can grant them.
- **Shape**: menu-bar only (`LSUIElement`), no sandbox, hardened runtime, Swift 6 language mode, `MainActor` default isolation, deployment target = the oldest macOS among the owner's Macs.
- **Code layout**: `Packages/<App>Core` holds pure logic (no AppKit/SwiftUI) with Swift Testing tests; `App/Sources` is the AppKit/SwiftUI shell with one composition root that builds everything in `applicationWillFinishLaunching`. Panels are `NSPanel`s with SwiftUI content.
- **Agent surface**: every user-visible command is reachable three ways that share one code path: the UI, a URL (`<app>://...`), and a command line tool, `<app> <command>`, that asks the running app and prints JSON. See "Diagnosable and drivable".
- **Dependencies**: Apple frameworks first; third-party only when established and widely used, and only with the owner's approval.
- **Native look, owner's taste**: plain dark surfaces; no Liquid Glass unless asked. Prototype any open-ended UI (screenshot or mock) before building it out.

## Diagnosable and drivable

An agent arriving after a failure, on a Mac it has never seen, must find out what happened without guessing. Snag is the reference implementation.

- **Every command has an outcome**: done, started, cancelled, ignored or failed, with a reason. It is logged and returned to the command line. A key press that is ignored gives the user a sign, such as a beep.
- **`<app> status`** prints the build's commit, permissions, what the app is doing now, jobs that have not finished, and recent errors. It must answer while other work is stuck. No answer at all is itself a finding: take a `sample` before restarting.
- **Nothing waits forever.** Calls into iCloud Drive, other apps or system services can hang for days. Run them on threads of their own, never on the main thread or Swift's shared pool, and put a time limit on anything the user is waiting for.
- **The app notices its own stalls**: a watchdog logs when the main thread or the shared pool stops, and a launch after a crash or force quit says so.
- **Logging**: `os.Logger`, subsystem = bundle ID. Use `.notice` or `.error` for anything needed later, since `.info` is gone within minutes and even `.notice` within days. Never log content: no captured or recognised text, note text, or window titles.

## Repository docs

`AGENTS.md` (with `CLAUDE.md` symlinked to it) records: what the tool replaces and the owner's scope rule; status split into built / verified by running / not verified; commands, including the command line tool and the log query; architecture; things that will bite. `README.md` is the owner's setup guide (permissions, system shortcuts to disable). Keep both current with each change.

## Backlog

The backlog is GitHub issues in the tool's repository; anything not done right away becomes one. Follow the `github-issues` skill.

## Verifying

`make test`, `make build` with no warnings in project code, then `make run` and drive the change through its command line tool; confirm visually with `screencapture` and in the log. Say plainly which keyboard, mouse and permission-gated behaviour could not be exercised.
