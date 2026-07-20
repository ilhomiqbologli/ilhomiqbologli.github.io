# Ilhom Yulbarskhonov — Portfolio Site

Plain HTML/CSS/JS, no build step, no dependencies. Ready to push straight to GitHub Pages.

## Files

```
portfolio-site/
├── index.html
├── styles.css
├── script.js
├── assets/
│   └── resume.pdf
└── README.md
```

## Deploy to GitHub Pages (username: `ilhomiqbologli`)

**Option A — personal site at `ilhomiqbologli.github.io` (recommended, cleanest URL)**

1. On GitHub, create a new repository named exactly `ilhomiqbologli.github.io`.
2. From this folder, run:
   ```bash
   cd portfolio-site
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/ilhomiqbologli/ilhomiqbologli.github.io.git
   git push -u origin main
   ```
3. Go to the repo's **Settings → Pages**. For a repo named `username.github.io`, Pages is usually enabled automatically from the `main` branch, root folder. If not, set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`, and save.
4. Site goes live at **https://ilhomiqbologli.github.io** (can take a minute or two on first deploy).

**Option B — project site at `ilhomiqbologli.github.io/portfolio`**

1. Create a repo named e.g. `portfolio`.
2. Same `git init` / `add` / `commit` / `push` steps as above, but point `origin` at that repo instead.
3. In **Settings → Pages**, set Source to `main` branch, `/ (root)`, save.
4. Site goes live at **https://ilhomiqbologli.github.io/portfolio**.

## Updating content later

- **Projects**: edit the `<article class="card">` blocks in `index.html` under `<section id="projects">`. Once you have real GitHub repos for the 5 projects, replace the "Code coming soon" badge with a link, e.g. `<a href="https://github.com/ilhomiqbologli/fraud-detection" class="card-badge">View code →</a>`.
- **Resume**: replace `assets/resume.pdf` with an updated export, keep the same filename so the download link keeps working.
- **Photo**: currently uses an "IY" initials avatar (`.avatar` in `index.html`/`styles.css`). To swap in a real photo, replace the `<div class="avatar">IY</div>` with `<img class="avatar" src="assets/photo.jpg" alt="Ilhom Yulbarskhonov">` and add the photo to `assets/`.
- Any text edit just requires editing `index.html` directly — no build/compile step, just commit and push.

## Custom domain (optional, later)

If you buy a domain, add a `CNAME` file in this folder containing just the domain (e.g. `ilhom.dev`), then point the domain's DNS at GitHub Pages per [GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).
