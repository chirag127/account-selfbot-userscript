# Account Self-Bot

Automates bulk actions on the user's **own account** at a human pace:

- **Discord** — bulk-delete your own messages in a channel, bulk-unfollow channels
- **X / Twitter** — bulk-unfollow accounts you follow

> ⚠️ This is a self-bot: it automates actions on *your* account. It is against
> Discord's and X's ToS (both prohibit automation of user actions) and can get
> your account rate-limited or banned. The design is deliberately
> **low-ban-risk**: own-account-only, a configurable human-pace delay, a
> dry-run mode, and a per-session cap. Use at your own risk.

## Install

[Install account-selfbot.user.js](https://github.com/chirag127/account-selfbot-userscript/raw/main/account-selfbot.user.js)

## Use

On a Discord channel page or an X following list, right-click:

| Platform | Actions |
|----------|---------|
| Discord | **Bulk delete own messages**, **Bulk unfollow channels** |
| X / Twitter | **Bulk unfollow (X)** |

All actions respect:

- **Dry run** (ON by default) — lists what would be done without doing it
- **Delay** (default 2000ms, + random jitter) — human-pace request spacing
- **Max per session** (default 50) — caps how many actions run in one go

## How it works

- **Own-account-only**: every action targets the logged-in user's own content
  (messages they posted, follows they made). It never touches other users' data.
- **Human-pace**: a configurable delay + random jitter between each action so
  the request pattern does not look like a burst.
- **Dry-run default**: the first run only reports what would be deleted /
  unfollowed. Flip to LIVE to actually act.
- **Per-session cap**: `maxPerSession` limits how many actions run before the
  user has to right-click again.
- **No credential theft**, no session injection, no multi-account — only the
  logged-in user's own account is affected.

## Safety

- Own-account-only: never touches other users' messages or follows
- Human-pace: 2s default + jitter; configurable
- Dry-run default: confirm before acting
- Per-session cap: 50 default; configurable
- No credential theft, no session injection, no multi-account

## Configuration

Settings live in `localStorage` under the key `account-selfbot`. Defaults:
`enabled: true`, `delayMs: 2000`, `dryRun: true`, `maxPerSession: 50`.
Change them from the right-click menu (Dry run toggle, Delay, Max per session).
Each action adds 0-499 ms of random jitter to the delay.

## Test

No automated tests. Syntax check: `node --check account-selfbot.user.js`.
Manual: install the script, open a Discord channel, right-click, pick
**Bulk delete own messages**, and confirm the dry-run toast shows a count.

## Project layout

- `account-selfbot.user.js` - the whole product (no build, no deps)
- `AGENTS.md` - agent instructions
- `okf/` - knowledge bundle (architecture, commands, decisions)
- `LICENSE` - MIT

## License

[MIT](LICENSE) © 2026 chirag127
