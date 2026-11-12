# Shader Workshop — static website

Static HTML/CSS site suitable for free hosting on **GitHub Pages** (or any static host).
No build step, no framework. The published page is the modern landing: [`index.html`](index.html) and [`style.css`](style.css) in this folder.

Also in this folder:

- [`comparison.js`](comparison.js) — feature matrix (Shadertoy · FragCoord · Workshop)
- [`comparison.css`](comparison.css) — table styling
- [`Official_Feature_Comparison.md`](Official_Feature_Comparison.md) — same matrix, plus the notes under each section
- [`Official_Feature_Comparison.html`](Official_Feature_Comparison.html) — the detailed page linked from the table footnote; same ratings and notes as the markdown
- [`download.html`](download.html) — free-beta chooser (Linux and Windows). It uses the same header and footer as `index.html`. “Free Beta” controls point here
- [`free_beta_links.txt`](free_beta_links.txt) — direct download URLs used by that page. Line 1 is Linux, line 2 is Windows

## Local preview

From this directory:

```bash
# Python
python3 -m http.server 8080

# or
npx --yes serve -p 8080
```

Then open `http://localhost:8080/`.

## GitHub Pages

1. Push this repo (or a dedicated site repo).
2. **Settings → Pages → Build and deployment**
   - Source: Deploy from a branch
   - Branch: `master` (or `main`) / folder **`/website`** if your host supports it  
     *GitHub only offers `/` or `/docs` on the branch root.*  
     Practical options:
     - Copy this `website/` folder to `docs/` at the repo root, **or**
     - Use a `gh-pages` branch whose root is this site, **or**
     - Keep a separate repo that only contains the site files.
3. Custom domain: point `shaderworkshop.com` at GitHub Pages if desired.

Deploy this `website/` folder as the site root. `download.html` and `Official_Feature_Comparison.html` sit next to `index.html`. Screenshots stay in `screenshots/`.

## Media

Screenshots live in [`screenshots/`](screenshots/) and are referenced from `index.html`. YouTube embeds on that page follow [`youtube_links.txt`](youtube_links.txt): the first watch URL is the first iframe, the second URL is the second iframe (`https://www.youtube.com/embed/<id>`).

### Links

Already wired to:

- [itch.io](https://rswinkle.itch.io/shader-workshop) — early-bird license, 20% off, includes future updates
- [free beta](download.html) — same-site Linux / Windows chooser. The buttons use the URLs in [`free_beta_links.txt`](free_beta_links.txt) (`?sw_dl=linux`, then `?sw_dl=windows`). Do not point Free Beta at the store product page. When a URL in that file changes, update `download.html` in the same change.
- [issue tracker](https://github.com/rswinkle/shader_workshop_tracker)
- [shaderworkshop.com](https://shaderworkshop.com)

Update YouTube channel / social icons when you have stable URLs.

## Updating the comparison table

The feature matrix is stored in three files. Ratings must match in all three, and the notes must match between the markdown and the HTML. A landing-page cell that disagrees with the detailed page is a bug.

- [`comparison.js`](comparison.js) — ratings rendered on `index.html`.
- [`Official_Feature_Comparison.md`](Official_Feature_Comparison.md) — the same ratings, plus the notes under each section.
- [`Official_Feature_Comparison.html`](Official_Feature_Comparison.html) — the detailed page. Edit the ratings and notes by hand so they stay identical to the markdown. `markdown2html.py` does not generate this page.

When a rating or a note changes, update every copy in the same change.
