---
type: Playbook
description: Commands and manual checks for the Account Self-Bot userscript.
tags: [userscript, commands, test]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

## Syntax check (verified 2026-12-07)

```sh
node --check account-selfbot.user.js && echo OK
```

Healthy output: `OK` (node prints nothing on success).

## Install (from AGENTS.md)

`sctl install ./account-selfbot.user.js` [GUESS: not run here; needs the workspace `sctl` tool and a browser].

## Manual test

Open a Discord channel, right-click, choose **Bulk delete own messages**.
Healthy output: a toast like `Dry run: N own messages would be deleted (enable live mode to actually delete)`.
