---
type: Policy
description: Design decisions visible in the Account Self-Bot code and docs.
tags: [userscript, safety, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- **Dry run by default**: `dryRun: true` until the user toggles LIVE.
- **Human pace**: 2000 ms default delay plus jitter.
- **Session cap**: 50 actions per run by default.
- **No floating UI**: settings only via the right-click menu.
- **Broad match, narrow menu**: `@match *://*/*` is declared, but the menu only appears on Discord and X.
- **Repo-local okf/**: AGENTS.md says docs live in `C:/ws/docs/okf`, but that path does not exist. The workspace rule requires a local `okf/` bundle, so one was added.
- **ToS risk**: automating account actions breaks Discord and X ToS. The user bears the risk.
