---
type: Architecture
description: Structure of the single-file Account Self-Bot userscript.
tags: [userscript, discord, x, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `account-selfbot.user.js` (v1.0.1). `@grant none`, `@run-at document-idle`, `@noframes`.

- **Options**: `getOpts`/`setOpts` read and write JSON in `localStorage['account-selfbot']`.
- **humanDelay(ms)**: waits `ms` plus 0-499 ms jitter.
- **toast(msg, kind)**: one fixed bottom element, fades after 1.8 s.
- **bulkDeleteOwnMessages**: reads `[data-channel-id]` and `[data-user-id]`, collects message rows, caps at `maxPerSession`, then clicks delete and confirm buttons with delays.
- **bulkUnfollowChannels**: clicks buttons in `[class*="follow-channel"], [data-following]`.
- **bulkUnfollowX**: clicks Unfollow/Following buttons and `confirmationDialogConfirm`.
- **openMenu / init**: a `contextmenu` listener shows a DOM menu only when the hostname ends in discord.com, x.com or twitter.com.

All actions work by DOM selectors and synthetic clicks. There are no API calls.

## Known gaps

- The own-message filter checks only that a row has an author element and a message id. It does not compare against the found user id. [GUESS] It may select other users' messages in practice; verify before LIVE use.
- Selectors are heuristic and may break when Discord or X change markup.
