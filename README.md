# Kiana Karami — Personal Website

A responsive, static personal website for Kiana Karami. Visual identity: deep navy, royal purple, azure blue, and jade green.

## Included
- Home, About, Research, Contact, and project detail pages.
- Projects: BALTRICK, Kimkia, MRI Image Analysis, MONOMAS, Quadratic Analyzer Pro, and Python Utilities.
- User-supplied profile photo in `assets/images/kiana-profile.webp`.
- Responsive navigation, project filters, reduced-motion support, SEO metadata, and social links.
- Netlify-ready static hosting configuration.
- Decap CMS starter under `/admin` for a GitHub-backed journal workflow (requires configuration).

## Preview locally
No build step is required. Open `index.html` in a browser, or run a local static server from this directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy on Netlify
1. Create a GitHub repository and upload the contents of this folder to its root.
2. Sign in to Netlify and choose **Add new site → Import an existing project**.
3. Connect the GitHub repository.
4. Use `.` as the publish directory. There is no build command.
5. Deploy. Netlify will provide a temporary public URL.
6. Add a custom domain later if desired.

You can also drag the folder's contents into Netlify Drop for a quick static preview, but Git-based deployment is better for ongoing management.

## How to manage your website
- For a simple update, edit the relevant HTML file or project page in GitHub's web editor and commit the change. Netlify automatically redeploys after each commit.
- Update the project cards in `index.html` and the matching page under `projects/` together.
- Replace the profile image by uploading a new file to `assets/images/` and updating the image path in `index.html`.
- A Decap CMS starter is included at `/admin`. It is not active until you configure a GitHub OAuth app/proxy, replace the repository and URL placeholders in `admin/config.yml`, and configure authentication. Do not share repository or OAuth secrets publicly.

## Contact form behavior
The contact form is configured for Netlify Forms. After deploying this site on Netlify, submissions should appear in the site dashboard under Forms. Configure email notifications in Netlify to receive alerts. Test a real submission after deployment. The form will not collect messages when hosted somewhere that does not support Netlify Forms unless you connect another form backend.

## Google Search
The site is technically crawlable (`robots.txt`, page titles, descriptions, and index/follow directives). Google indexing is not automatic or guaranteed. After deploying:
1. Choose a domain or use the final Netlify URL.
2. Verify the site in Google Search Console.
3. Add a `sitemap.xml` containing the final public URLs and submit it in Search Console.
4. Request indexing for the homepage and important project pages.
5. Keep the site public, fast, mobile-friendly, and updated.

A search result may take days or longer to appear. Do not use a temporary preview URL as a permanent canonical URL. Add canonical URLs and a sitemap only after choosing the final public domain.

## LinkedIn
The Connect buttons open the supplied LinkedIn profile. Visitors can view the profile and use LinkedIn's own Connect/Message features. The website does not send LinkedIn connection requests automatically; LinkedIn requires visitors to act on its platform.

## Privacy and accuracy
The profile image and email are public on this site. Consider whether you want them publicly visible before deploying. Project statuses are intentionally conservative. Kimkia is marked as private development, and no clinical diagnostic or validated performance claims are made.
