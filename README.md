# Ian Monson — Portfolio

Minimalist, animated, static portfolio. Plain HTML, CSS and JavaScript, with no build step.

## Structure

```
index.html        – content and layout
styles.css        – design, animations, responsive rules
script.js         – interactions (loader, reveal, filters, apparel carousel, lightbox)
circuit.js        – animated circuit-board background
vercel.json       – Vercel config
assets/
  photo.jpg       – your portrait (optional)
  apparel/        – apparel design images (.webp) used by the carousel
```

## Edit your content

Search `index.html` for `EDIT` comments.

- **Apparel carousel:** copy one `<button class="a-card">` block, then change `data-img`, `data-title`, the `src`/`alt` and the two text lines. Put the image in `assets/apparel/` (about 1400px wide, .webp or .jpg). The scroll speed is `A_SPEED` in `script.js`.
- **Other work tiles:** set `data-img` and the title on each `<a class="tile">`.
- Bio, experience, contact email and social links.

Colors and fonts live at the top of `styles.css` (`:root`).

## Run locally

```bash
npx serve .
```

## Deploy (GitHub + Vercel)

```bash
git init
git add .
git commit -m "Portfolio"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo>.git
git push -u origin main
```

Then at vercel.com choose **Add New → Project**, import the repo, and click **Deploy**.
Framework preset: **Other**. Leave the build command empty. Every push to `main` redeploys automatically.

## Security

- `vercel.json` sends strict security headers (Content-Security-Policy, HSTS, X-Frame-Options, Permissions-Policy, COOP/CORP). Keep it in the repo root.
- The site has no forms, no logins and no stored data, and runs no inline scripts or third-party scripts.
- Do not put passwords, keys, `.env` files or private documents in this repo: everything in it is public once deployed.
- If you add a new external service (analytics, a form, a map), it must be added to the Content-Security-Policy in `vercel.json` or the browser will block it.
- Security contact: `/.well-known/security.txt`

## Security notes

- Security headers (CSP, HSTS, frame, referrer, permissions) are set in `vercel.json`.
- No forms, cookies, logins or third-party scripts. The only external request is Google Fonts (CSS and font files).
- Never commit passwords, API keys or `.env` files. Do not keep zip files or backups in the repo; everything in it is public.
- Turn on 2-step verification for GitHub, Vercel and the Gmail account used on the site.
