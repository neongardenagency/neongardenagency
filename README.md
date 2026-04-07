# Neon Garden Agency — Static Site Starter

This is a lightweight placeholder website for `neongardenagency.com`.

## Files
- `index.html` — homepage
- `models.html` — public model roster
- `music.html` — music division and current releases
- `world.html` — lore/world teaser page
- `about.html` — studio overview
- `contact.html` — contact placeholder
- `style.css` — shared styling
- `script.js` — simple nav highlighting

## Fast GitHub Pages setup
1. Create a new GitHub repository named `neongardenagency-site` or whatever you want.
2. Upload all files from this folder to the repository root.
3. In GitHub, go to **Settings → Pages**.
4. Under **Build and deployment**, choose:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/** (root)
5. Save. GitHub will publish the site at a `github.io` address.

## Connect your custom domain
After Pages is live:
1. In **Settings → Pages**, enter your custom domain:
   - `neongardenagency.com`
2. Create a file named `CNAME` in the repo root containing exactly:
   - `neongardenagency.com`
3. In Squarespace domain DNS, point the domain to GitHub Pages.

## GitHub Pages DNS records
At the root domain (`@`), add A records pointing to:
- 185.199.108.153
- 185.199.109.153
- 185.199.110.153
- 185.199.111.153

For `www`, add a CNAME pointing to:
- `<your-github-username>.github.io`

Replace `<your-github-username>` with your actual GitHub username.

## Easy first tweaks
- Replace placeholder contact emails in `contact.html`
- Add real links in `music.html`
- Swap CSS-only visuals for your own images later
- Add social links in the footer

## Suggested next iteration
- Add real Luma-9 art to the hero and featured model section
- Add one dedicated page per model
- Add embedded YouTube videos
- Add a stronger homepage CTA once Neon Garden expands beyond placeholder mode
