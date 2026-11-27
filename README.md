# Amos Adebo — Operations & HSE Data Analytics Portfolio

A responsive, static portfolio website for presenting work across operations analytics, digital operational systems, HSE performance and quality / food safety analytics.

## Project structure

- `index.html` — master portfolio homepage
- `projects/manufacturing-analytics.html` — published manufacturing analytics case study
- `projects/sanitation-management.html` — sanitation-system prototype case study
- `assets/styles.css` — site-wide styling
- `assets/case-study.css` — case-study page styling
- `assets/site.js` — mobile navigation and current-year footer
- `assets/favicon.svg` — simple portfolio favicon

## Current content status

- Manufacturing analytics: published case study; source project remains at the existing GitHub Pages site and repository.
- Digital housekeeping and sanitation management: prototype in development. The page explicitly identifies current test evidence and remaining assurance work.
- HSE analytics and food safety analytics: described as future portfolio pillars, not completed projects.

## Preview locally

Open `index.html` in a modern browser. The site is static and does not require Node.js, a framework, a database or a build step. Google Fonts are loaded from Google Fonts when internet access is available; system fallback fonts are specified.

## Publish with Cloudflare Pages and GitHub

1. Create a **new** GitHub repository named `amos-adebo-master-portfolio`. Do not rename or overwrite the existing `dry-fruit-manufacturing-analytics` repository.
2. Upload the contents of this folder to the root of the new repository. Ensure `index.html` is at the repository root, not inside an extra nested folder.
3. In Cloudflare, open **Workers & Pages** and choose **Create application → Pages → Connect to Git**.
4. Connect GitHub and select only the new `amos-adebo-master-portfolio` repository when granting repository access, if the permission screen offers that option.
5. Configure the deployment:
   - Production branch: `main`
   - Framework preset: `None`
   - Build command: `exit 0` (or leave blank if the current setup flow recommends no command)
   - Build output directory: `.`
   - Root directory: `/` or leave the default repository root
6. Deploy. Cloudflare Pages will provide a `*.pages.dev` address. Test the homepage and both project case-study pages on desktop and mobile.
7. Future changes pushed to the connected production branch will trigger a new deployment.

Cloudflare's current instructions for static HTML and Git integration:
- https://developers.cloudflare.com/pages/framework-guides/deploy-anything/
- https://developers.cloudflare.com/pages/get-started/git-integration/

## Before publishing

- Confirm that the displayed name, headline, professional summary and external profile links are correct.
- Review every project statement for accuracy and remove anything that should not be public.
- Do not upload live workplace records, personal data, staff information, credentials, API keys, private spreadsheets or internal system URLs.
- Keep the sanitation system's operational backend separate from this public portfolio. Use synthetic or anonymised records in any public demonstration.
- Add a professional contact email only if you deliberately choose an address suitable for public display. No email address has been invented or added here.

## Editing

Edit the HTML files directly. Keep project status labels accurate as projects progress. The site uses relative links, so the project pages will continue to work when hosted at the repository root on Cloudflare Pages.
