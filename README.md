# Mohammed Thariq E — Principal Solutions Architect portfolio

Live site: https://tshapedarch2026.github.io/mohammed-thariq-e.github.io/

A responsive, static portfolio for GitHub Pages: plain HTML, CSS and JavaScript, with no build step. Content mirrors the current résumé and LinkedIn profile; keep all three in sync and add metrics only when they are accurate and shareable.

## Files

- `index.html` — page content, SEO meta tags, Open Graph / Twitter cards and schema.org `ProfilePage` + `Person` JSON-LD
- `styles.css`, `script.js` — design and mobile navigation
- `og-image.png` — 1200×630 preview image used when the link is shared on LinkedIn, WhatsApp, Slack or X
- `favicon.svg` — browser tab icon
- `sitemap.xml` — submit this to Google Search Console and Bing Webmaster Tools
- `.nojekyll` — serve files as-is on GitHub Pages

## Getting found

1. Add the site URL to the **Contact info → Website** field and the **Featured** section on LinkedIn.
2. Verify the site in [Google Search Console](https://search.google.com/search-console) (URL-prefix property, HTML-tag method) and submit `sitemap.xml`.
3. Re-check the link preview with LinkedIn's [Post Inspector](https://www.linkedin.com/post-inspector/) after each content change.
4. Update `<lastmod>` in `sitemap.xml` when content changes.

Note: `robots.txt` is only read at a domain root, so it has no effect on a project site like this one. Renaming the repository to `tshapedarch2026.github.io` would give a shorter root URL (`https://tshapedarch2026.github.io/`); update the canonical, Open Graph and sitemap URLs if you do.

## Publish with GitHub Pages

Settings → Pages → Deploy from a branch → `main` / `(root)`.
