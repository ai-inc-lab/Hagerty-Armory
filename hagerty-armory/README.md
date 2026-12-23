# Hagerty Armory website

A responsive, static HTML/CSS/JavaScript website designed for GitHub and Cloudflare Pages.

## Files
- `index.html` — site content and structure
- `styles.css` — responsive visual design
- `script.js` — mobile navigation and inquiry form
- `_headers` — basic security headers for Cloudflare Pages

## Before publishing
1. Confirm the published address, phone number, email, FFL details, and service descriptions are accurate and current.
2. Add real shop photography and confirm you have rights to use it. Current photography is loaded from Unsplash URLs.
3. Have the final service descriptions, intake process, privacy notice, and legal/compliance language reviewed for the actual business and jurisdiction.

## Deploy to Cloudflare Pages from GitHub
This is a static site; it requires no build step.

1. Create a new GitHub repository, such as `hagerty-armory`.
2. Upload the contents of this folder to the repository root (make sure `index.html` is at the top level).
3. In Cloudflare, open **Workers & Pages** → **Create application** → continue to **Pages** → **Import an existing Git repository**.
4. Choose the GitHub repository and configure:
   - Production branch: `main`
   - Framework preset: `None`
   - Build command: leave blank (or `exit 0` if the dashboard requires a command)
   - Build output directory: `/` (repository root)
5. Save and deploy. Cloudflare Pages will provide a `*.pages.dev` address and redeploy on future pushes.

Official guide: https://developers.cloudflare.com/pages/framework-guides/deploy-anything/

## Contact form
The form currently prepares an email using `mailto:`. It does not store or transmit form submissions to a server. Replace the placeholder email before launch. For a hosted form endpoint, connect a service such as Formspree or implement a Cloudflare Pages Function.

## Business details currently displayed
- 201 W North St, McArthur, OH 45651
- (740) 253-4174
- hagertyarmory@gmail.com
- Home-based FFL dealer; local pickup by appointment
- Type 07 FFL details and listed customization / gunsmithing services
