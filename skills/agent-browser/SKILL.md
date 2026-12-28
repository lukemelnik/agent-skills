---
name: agent-browser
description: "Use for any web browser work: pages, clicks, forms, screenshots, console/network, responsive, accessibility, Web Vitals, iOS Safari in the Simulator. Isolated headless `agent-browser` CLI, never the user's Chrome."
---

# agent-browser

`agent-browser` (Homebrew, Vercel Labs) runs its own headless Chrome per named session, so parallel agents never share a browser.

1. Read its guide: `agent-browser skills get core` (`skills list` shows the others).
2. Use your own session for the whole task:

   ```bash
   export AGENT_BROWSER_SESSION="$(agent-browser session id --scope worktree --prefix task)"
   ```

3. Run `agent-browser close` when done.

- Never drive the user's own browser: no `--auto-connect`, `--profile` or `--cdp` to their Chrome unless the user asks in this conversation.
- Launching your own session needs no permission.
- Use synthetic accounts. Never print cookies, tokens or signed links. Prefer `--allowed-domains` when a session touches sensitive data.
- When iOS behaviour matters (PDF, video, Safari quirks), use real Safari in the Simulator: `agent-browser -p ios --device "iPhone 16 Pro" open <url>`.
