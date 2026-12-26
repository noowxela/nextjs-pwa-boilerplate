# Install prompt and GitHub Pages export

The `Install App` section offers installation when the browser supports it. Separately, GitHub Pages publishes a static export of the UI where the push panel is replaced by a note.

## Sub-features

- `install-section` shows `Install App` with either `Install app` or an explanation.
- `pages-export-builds` builds the static export.
- `pages-export-note` shows the static push-panel note instead of `Subscribe`.

## How to get to it (user POV)

- Open `/` and scroll to `Install App`.
- Open the GitHub Pages site for the static export.

## Driving it with verify-web

- **Install section.** `$V browser goto /`, `$V browser text`; expect `Install App`.
- **Static export.** Run `GITHUB_PAGES=true npm run build` and confirm `out/index.html` exists; save the log with `$V evidence pages-build.log < out/... ` or by redirecting the build output.
- **Static note.** Serve `out/` on another port (`python3 -m http.server 47xx --directory out`) and check `/nextjs-pwa-boilerplate/` contains `Subscribe and send run on your machine`.

## Gotchas

- `beforeinstallprompt` does not fire in headless Chrome, so the `Install app` button is usually replaced by the explanatory text.
- The export uses basePath `/nextjs-pwa-boilerplate`; open that path, not `/`.
- Twin repo: `nextjs-pwa-boilerplate-fcm`.
