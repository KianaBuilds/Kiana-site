# Kiana Karami — Personal Website

A responsive static portfolio for GitHub Pages.

## Publish with GitHub Pages
1. Keep the website files in the repository root.
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**.
4. Select branch `main` and folder `/(root)`.
5. Save and wait for the Pages workflow to finish.

The project site URL is:
`https://kianabuilds.github.io/Kiana-site/`

## Files
- `index.html` — homepage
- `style.css` — shared styles
- `main.js` — navigation and project filters
- `*.html` — individual information and project pages
- `favicon.svg` — browser icon

Keep the existing `kiana-profile.webp` file in the repository root. The homepage uses that filename and falls back to initials if the image is unavailable.

## Hosting notes
- No build command is required.
- All internal links and assets use root-relative paths suitable for this project subpath.
- The contact section uses email and LinkedIn links; it does not depend on Netlify Forms.
- Decap CMS is not required for this static website. The homepage no longer loads the CMS login screen.
