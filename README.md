# BAJI Welfare Charitable Trust – website

Plain static site (no build step). Everything sits in one flat folder.

## Publish on GitHub Pages
1. Create a repo and upload **all files in this folder** (keep `.nojekyll` and `.github`).
2. Repo **Settings → Pages → Deploy from a branch → main / (root)** → Save.
3. Your site appears at `https://<user>.github.io/<repo>/` in about a minute.

## Adding or changing images (no paths, no code)
Drop image files into the repo (any format: jpg, png, webp…). Nothing else to edit.

- **Fixed spots** – name the file after the spot and it replaces the current photo:
  `hero`, `founder`, `food`, `grocery`, `health`, `education`, `mission`, `about`
  (e.g. `founder.jpg`). If both `founder.jpg` and `founder.webp` exist, the `.jpg` wins; delete old versions you no longer want.
- **Gallery** – every other image appears automatically. The **file name becomes the caption**
  (`school-kit-distribution.jpg` → "School Kit Distribution"). Numbers at the start set the order (`01-`, `02-` …).
  Start a name with `_` to keep an image out of the gallery.
- New uploads show up after GitHub finishes publishing (~1 min). Visitors may see them up to 5 min later.
- Tip: keep photos under ~300 KB (resize to ~1200 px wide) so the site stays fast on mobile data.

## Custom domain
Uncomment the `github-repo` line in `index.html` and set it to `OWNER/REPO` so new uploads are still detected.

## How it works
`.github/workflows/update-assets.yml` refreshes `assets.json` on every upload; the site also asks GitHub for the
file list directly. All links are relative, so it works at `/<repo>/` and on a custom domain.
