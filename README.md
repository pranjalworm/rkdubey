# rkdubey

Official website of RK Dubey

## Requirements

- [Hugo](https://gohugo.io/) **v0.158.0 or newer** (extended). Templates use `site.Language.Locale`, which was added in v0.158.0.
- Local development builds with the current Homebrew Hugo (`hugo version` → v0.163.3).

## Commands

```bash
hugo server          # local dev server with live reload
hugo                 # production build into public/
hugo new content/blog/<slug>.md
```

Drafts are excluded by default; pass `-D` to `hugo server` or `hugo` to include them.

## Deployment

Deploys are handled by Cloudflare Pages (project `rkdubey`), triggered on every push to `main`.

- Build command: `hugo`
- Output directory: `public`
- Hugo version: pinned via the Pages env var `HUGO_VERSION=0.163.3` (both production and preview)

Without that pin, the build image falls back to its default Hugo, which is older than v0.158.0 and fails on `site.Language.Locale`. If you bump the local Hugo version, update `HUGO_VERSION` in the Pages project settings too.
