# Moonshot website

Static, cursor-interactive site (plain HTML, CSS and JavaScript, no build step).

## Files
- `index.html` — the whole page
- `assets/` — all images and the logo
- `vercel.json` — Vercel settings (caching for images)

## Preview locally
Open `index.html` in a browser, or run `npx serve .`

## Deploy: GitHub + Vercel
1. Create a new GitHub repository and upload everything in this folder (keep the `assets` folder).
2. Go to vercel.com, choose **Add New → Project**, and import the repository.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
4. Click **Deploy**. Vercel gives you a live link.

To update the site later, change the files in GitHub; Vercel redeploys automatically.
