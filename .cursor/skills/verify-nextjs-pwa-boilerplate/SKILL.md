---
name: verify-nextjs-pwa-boilerplate
description: Launch the nextjs-pwa-boilerplate Next.js PWA (VAPID web push) on an isolated port and drive its homepage like a user in headless Chrome to prove a change works. Use after editing app/, lib/ or next.config.ts, before claiming a change is done.
---

# Verify nextjs-pwa-boilerplate

`nextjs-pwa-boilerplate` is a Next.js App Router PWA with VAPID web push. The homepage (`/`) has three sections: **Notification settings check** (buttons `Refresh status`, `Allow for this site`, `Show test banner`), **Push Notifications** (button `Subscribe`; after subscribing `Unsubscribe` and `Send Test`), and **Install App** (button `Install app` when the browser offers it). Server Actions in `app/actions.ts` store push subscriptions under `data/` (gitignored).

Two builds exist: the normal server build (`npm run build` + `next start`, Server Actions work) and the GitHub Pages static export (`GITHUB_PAGES=true npm run build` -> `out/`, where `app/push-panel-pages.tsx` replaces the push panel with a note that subscribe/send only run on `npm run dev`). This skill verifies the **server build**.

All commands run from the repo root. The driver is `.cursor/skills/verify-nextjs-pwa-boilerplate/scripts/verify-web.cjs` (Node 22+, no dependencies; browser commands need Chrome/Chromium, override with `CHROME=/path/to/chrome`). Run it with no arguments to list its commands. Settings (port, build, serve command, ready check) are in `.cursor/skills/verify-nextjs-pwa-boilerplate/verify.config.json`.

```bash
V=.cursor/skills/verify-nextjs-pwa-boilerplate/scripts/verify-web.cjs
```

Read `features/README.md` first, then the feature file for the behaviour you are proving.

## Launch

```bash
$V launch --port 4711 --evidence /tmp/verify-nextjs-pwa-boilerplate-evidence
```

- Runs `npm ci` if `node_modules/` is missing, then `npm run build` (server build, includes TypeScript check), then starts `next start` on `127.0.0.1:<port>` detached. Ready means `GET /` returns 200 and the HTML contains `Notification settings check`.
- No `.env.local` is needed to render the page. Do not create one with real VAPID keys for verification; never commit `.env*` (except `.env.example`), `data/` or `certificates/`.
- The default dev port in the README is 3000; this skill uses 4711 so it never collides with a dev server.

- Options: `--port` (default 4711), `--evidence` (default `/tmp/verify-nextjs-pwa-boilerplate-evidence`), `--no-build` (skip the build step and reuse the previous output).
- State (pids, port, evidence dir, HEAD at launch) is written to `${VERIFY_STATE:-/tmp/verify-nextjs-pwa-boilerplate-state.json}`. For a parallel run give each run its own `VERIFY_STATE`, port and evidence dir.
- `launch` refuses a port that already answers HTTP and a second launch while the state file's instance is alive. Never drive a server someone else started.

## Doctor

```bash
$V doctor
```

Read-only. Prints JSON and exits non-zero when the instance is not worth driving. Checks: server pid alive; `GET /` is 200; the port is owned by our server (`ss`); HEAD at launch vs HEAD now (relaunch after code changes when the server serves a build). Run it first whenever something looks off.

## Drive

```bash
$V browser goto [PATH]                 # open BASE_URL + PATH (resets any selected iframe)
$V browser click 'CSS'                 # real mouse click at the element's centre
$V browser fill 'CSS' 'text'           # focus, clear, type (inputs)
$V browser select 'CSS' 'value'        # choose an <option>
$V browser press Enter                 # Enter, Escape, Tab, Space, arrows, single keys
$V browser text [CSS]                  # visible text (default body)
$V browser aria [CSS]                  # roles/tags + accessible names
$V browser eval "JS expression"        # evaluate in the page, prints JSON
$V browser frame [CSS]                 # drive inside an <iframe> (default first iframe, same-origin only)
$V browser main                        # back to the top-level page
$V browser viewport 390 844            # resize (phone)
$V browser screenshot NAME             # -> <evidence>/NAME.png
$V browser console                     # console errors / uncaught exceptions so far
$V http GET /some/path                 # plain HTTP against the verification server
```

Stable handles: headings `h3` `Notification settings check`, `Push Notifications`, `Install App`; buttons by visible text `Refresh status`, `Allow for this site`, `Show test banner`, `Subscribe`, `Install app`. Buttons have no ids, so click them by text via `browser eval` to find them, or use `browser aria` and then a CSS selector such as `button` plus index. Example to click a button by its label:

```bash
$V browser eval "(() => { const b=[...document.querySelectorAll('button')].find(b=>b.textContent.trim()==='Show test banner'); b.setAttribute('data-verify','banner'); return !!b; })()"
$V browser click '[data-verify=banner]'
```

The `data-verify` attribute is verification scaffolding in the live DOM only; it is never written to source.

Prefer clicking real controls over setting state. Use `browser aria` to find the accessible name before clicking.

## Evidence

```bash
$V evidence NAME.txt "$($V browser text)"
some-command | $V evidence transcript.txt
```

- Evidence goes to the `--evidence` directory (default `/tmp/verify-nextjs-pwa-boilerplate-evidence`), outside the run dir, so cleanup keeps it. The build log is saved there as `build.log`; `cleanup` also copies recorded console errors there as `console-errors.jsonl`.
- Proof standard: exercise the real user path (click the button, type in the search box), capture the action and the resulting state (screenshot before + after, plus visible text or a DOM value), and check side effects where there are any.
- **Stand-in:** real push delivery (PushManager subscription, VAPID signing and web-push delivery), the OS notification banner, and PWA install prompts need VAPID keys, notification permission and often HTTPS. Headless Chrome on the verification machine does not grant notification permission, so those flows stay unverified until run on a real browser with credentials; say so when reporting. The rendered homepage, the permission-status text and the `Show test banner` message are fully verifiable.
- Also prove the GitHub Pages export still builds when you touch `next.config.ts` or the push panel: `GITHUB_PAGES=true npm run build` must succeed and produce `out/index.html` (record the log as evidence).

## Cleanup

```bash
$V cleanup
```

Stops only the Chrome and server processes recorded by this run's `launch` (plus their children), deletes the run dir under `/tmp`, removes the state file, and reports whether anything is still alive or listening. It never deletes the evidence directory and lists the evidence files that remain. Never kill processes by name (`pkill chrome`, `pkill node`): other runs or agents share the machine.

## Helpers

- `.cursor/skills/verify-nextjs-pwa-boilerplate/scripts/verify-web.cjs` — executable Node script, the only helper. Commands: `launch`, `doctor`, `browser <goto|eval|click|click-at|fill|select|press|text|aria|screenshot|frame|main|console|viewport>`, `http`, `evidence`, `cleanup`, `status`.
- `.cursor/skills/verify-nextjs-pwa-boilerplate/verify.config.json` — app name, default port, build and serve commands, base path, ready check.
