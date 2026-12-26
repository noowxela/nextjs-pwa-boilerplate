# Notification settings check

The homepage section that tells the user whether the browser supports notifications and push, what the site permission is, and whether a test banner can be shown.

## Sub-features

- `notif-status` lists `Notification API`, `PushManager` and `Site permission`.
- `notif-refresh` re-reads the status with `Refresh status`.
- `notif-banner-without-permission` explains that permission is needed when `Show test banner` is clicked before granting.
- `notif-allow` requests site permission with `Allow for this site`.

## How to get to it (user POV)

- Open `/` and scroll to `Notification settings check`.

## Driving it with verify-web

Preconditions: the app is healthy at `http://127.0.0.1:4711`.

- **Open.** Run `$V browser goto /`. The text contains `Notification settings check` and `Site permission:`.
- **Before.** Run `$V browser screenshot notif-01-before`.
- **Test banner.** Mark and click the button: `$V browser eval "(() => { const b=[...document.querySelectorAll('button')].find(b=>b.textContent.trim()==='Show test banner'); b.setAttribute('data-verify','banner'); return !!b; })()"` then `$V browser click '[data-verify=banner]'`. With permission not granted, a message `Site permission is not granted yet. Click “Allow for this site” first.` appears.
- **Proof.** Run `$V browser text` and `$V browser screenshot notif-02-after`; save the text with `$V evidence notif-02-after.txt "..."`.

## Gotchas

- Headless Chrome reports permission `denied` or `default` depending on flags; assert on the message text, not on a specific permission value.
- Granting permission cannot be automated reliably in headless Chrome; report `notif-allow` as unverified unless a real browser is used.
