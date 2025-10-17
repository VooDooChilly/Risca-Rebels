# Risca Rebels — Static Website

This is a small static website for the Risca Rebels Wargaming Club.

## Contents
- `index.html` — main site
- `styles.css` — styling
- `script.js` — tiny script (smooth scrolling)
- `assets/` — logo and placeholder images

## Deploying on GitHub Pages (quick)
1. Create a new GitHub repository (public) named e.g. `risca-rebels-site`.
2. Upload these files to the repository root (you can drag & drop the ZIP contents in the web UI).
3. Go to **Settings → Pages** (or **Settings → Pages** on older UI).
4. Select the branch `main` (or `master`) and `/ (root)` folder, then save.
5. GitHub will provide a URL like `https://<your-username>.github.io/risca-rebels-site/` — wait a minute and the site should be live.

## Alternative: Push with Git (recommended if you know git)
```
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<your-username>/risca-rebels-site.git
git push -u origin main
```
Then enable Pages as above.

## Customise
- Replace `assets/logo.png` with any updated logo (keep filename or update `index.html`).
- Replace the placeholder images in `assets/` with real photos; keep the filenames or edit `index.html`.
- Update the Facebook/Discord links in the Join section.

If you want, I can also:
- Add an events JSON file + small admin script for easier event updates.
- Convert this to a multi-page site or add a contact form (requires external service).

Enjoy — and tell me which links to replace and any text changes and I'll update the package.
