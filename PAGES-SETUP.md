# Activating GitHub Pages for MagicReader

The HTML site under `docs/` is ready to serve. To actually publish it:

## One-time setup

### 1. Create the GitHub repo

```bash
# From the repo root
gh repo create magicreader --public --source=. --remote=origin
# OR if you want a private repo:
# gh repo create magicreader --private --source=. --remote=origin
#   (Pages still works on private repos under Pro/Team plans)
```

The repo name `magicreader` (lowercase) matches the URLs already baked into `docs/index.html`, `docs/privacy/index.html`, `docs/support/index.html`, and `URLS.md`. If you pick a different name, update those four files (search/replace `/magicreader/` &rarr; `/<your-name>/`).

### 2. Push

```bash
git push -u origin main
```

The first push is large (~1.5 GB, mostly the Kokoro folder). Allow ~10 min depending on upload speed. Post-v1.0, see Linear ENG-73 to migrate Kokoro out of the repo.

### 3. Enable Pages

```bash
# CLI path:
gh api -X POST /repos/ajeenkya/magicreader/pages \
  -f source[branch]=main \
  -f source[path]=/docs
```

Or via the web UI:

1. Open `https://github.com/ajeenkya/magicreader/settings/pages`
2. Source: **Deploy from a branch**
3. Branch: **main** &mdash; Folder: **/docs**
4. Save

Build takes 1&ndash;2 minutes. Pages reports the live URL once it's done.

### 4. Verify the URLs resolve

```bash
curl -I https://ajeenkya.github.io/magicreader/
curl -I https://ajeenkya.github.io/magicreader/privacy/
curl -I https://ajeenkya.github.io/magicreader/support/
```

All three should return `HTTP/2 200`. Test in a browser too &mdash; mobile and desktop &mdash; before pasting into App Store Connect.

### 5. Paste into App Store Connect

See [`URLS.md`](../URLS.md) at the repo root for the exact values to paste.

## Updating content later

The HTML pages in `docs/` are hand-maintained. To update:

1. Edit `docs/privacy-policy.md` (the markdown source of truth).
2. Mirror the change into `docs/privacy/index.html` (or `docs/support/index.html`).
3. Commit and push. Pages rebuilds automatically.

Jekyll is **disabled** by the `.nojekyll` file in `docs/`. Don't remove that file unless you're switching to Jekyll-based markdown rendering (which would require a `_config.yml`, layouts, and front matter on every page).

## Why this layout

| Choice | Why |
|---|---|
| Serve from `/docs` on `main` | Built-in GitHub Pages option, no GitHub Actions needed. |
| Hand-written HTML, no Jekyll | Two pages don't justify a build step. The styling is minimal Apple-system fonts + dark-mode aware. |
| `/privacy/index.html` instead of `/privacy.html` | Gives clean URLs (`/privacy` instead of `/privacy.html`). |
| `.nojekyll` present | Tells Pages to skip Jekyll processing, serving files as static. Also means the existing `.md` research files in `docs/` are served raw &mdash; that's fine, none of them are sensitive. |

## Future: custom domain

If you buy `magicreader.app`, see the "Custom domain" section in [`URLS.md`](../URLS.md).
