# nextjs-pwa-boilerplate agent notes

Next.js App Router PWA. See `.cursor/skills/verify-nextjs-pwa-boilerplate/SKILL.md` for verification.

## Verification and guardrails

Before claiming a change is done, prove it with `.cursor/skills/verify-nextjs-pwa-boilerplate/SKILL.md` (evidence in `/tmp/verify-nextjs-pwa-boilerplate-evidence/`).

| Rule | Enforced by |
| --- | --- |
| Never commit `.env*` (except `.env.example`), `*.pem`, `data/` or `certificates/` | `node scripts/check-repo.mjs` + `.gitignore`, run in CI |
| `package.json` and `package-lock.json` stay in sync | `node scripts/check-repo.mjs` (lockSync), run in CI |
| Both the server build and the GitHub Pages static export (`GITHUB_PAGES=true`) build, and TypeScript passes | `npm run build` twice in `.github/workflows/ci.yml` |
| Do not modify `.github/workflows/pages.yml` unless the deploy itself changes | review only |
| Push delivery (subscribe/send) needs real keys and permission; the local verification stand-in does not cover it | say so in the PR (review only) |
