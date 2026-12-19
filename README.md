# Finlok — Trade Finance Consultancy Website

A responsive, static consultancy website for GitHub Pages. Built with plain HTML, CSS and JavaScript; no build step or Node.js is required.

## Files
- `index.html` — website content and structure
- `styles.css` — responsive design
- `script.js` — mobile navigation, year and email enquiry form
- `favicon.svg` — Finlok favicon
- `CNAME` — custom domain (`finlok.com`)

## Before publishing
1. Confirm that every service listed is actually offered by your consultancy; remove or edit any that are not.
2. Replace the sample email address `hello@finlok.com` in `index.html` and `script.js` if needed.
3. Add your name, professional biography, relevant experience, location, phone number and LinkedIn profile if you want them public.
4. Review the website's scope and disclaimer so it accurately reflects your qualifications and the services you are authorised to provide.

## Publish with GitHub Pages
1. Create a GitHub repository (for example, `finlok`).
2. Upload the contents of this folder to the repository root.
3. Open **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
4. In the Custom domain field, enter `finlok.com` and save. Keep the `CNAME` file in the repository root.
5. At your domain registrar, configure these DNS records:

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | YOUR-GITHUB-USERNAME.github.io |

Replace `YOUR-GITHUB-USERNAME` with your GitHub username. Remove conflicting A/AAAA/CNAME parking records for `@` or `www`, but do not remove email-related MX/TXT records.
6. After GitHub verifies the domain and DNS has propagated, enable **Enforce HTTPS** in Settings → Pages.

DNS propagation may take up to 24 hours.

## Contact form note
The contact form uses a `mailto:` link. It opens the visitor's default email application and does not send or store form submissions on the website. For a hosted form that works without an email client, connect a form service or build a backend endpoint.
