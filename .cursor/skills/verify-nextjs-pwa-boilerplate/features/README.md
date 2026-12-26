# nextjs-pwa-boilerplate verification map

This directory is the maintained source for verifying the user-facing behaviour of `nextjs-pwa-boilerplate`. Read this index first, then open the feature file for the behaviour you are proving.

## Baseline preconditions

- Launch at `http://127.0.0.1:4711` (server build, no `.env.local`).
- Run `$V doctor` and require `ok: true`.
- Never drive port 3000/3002 or an instance this run did not start.

## Proof and skip reporting

- Capture the user action and the resulting state, not only the final screen.
- Name artifacts with the feature id, e.g. `<feature>-01-before.png`, `<feature>-02-after.png`.
- Report an unreachable path with the attempted command and the unmet precondition. Do not report a skipped entry point as verified through a different path.
- Never weaken a journey to make it pass; record the failure and the reason in that feature's `Gotchas`.

## Features

- [Notification settings check](./notification-settings.md) — shows site notification permission and test-banner feedback
- [Push subscribe panel](./push-subscribe.md) — subscribe / unsubscribe / send test push
- [Install prompt and GitHub Pages export](./install-and-pages-export.md) — install section plus the static export published to Pages
