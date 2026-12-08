# GermanSandoval.tech - consulting and digital products

Bilingual static site for GitHub Pages. No build step or server required.

## Deploy
1. Back up the current repository or create a new branch.
2. Copy this folder's contents to the repository root, including downloads and docs, and remove the old lowercase readme.md (now in docs).
3. Keep CNAME as germansandoval.tech; retain existing DNS.
4. Push and publish through the existing GitHub Pages workflow. Check both languages and CTAs on the live domain.

## Before commercial launch
- Review proposed USD prices and scope in index.html and both dictionaries in script.js.
- The lead form prepares an email to the original portfolio email address. It does not submit, store or send leads. Visitors can copy the draft or use direct email/LinkedIn. Update all matching email strings in index.html and script.js to change the address.
- Discovery calls are email requests, not confirmed bookings. Connect your own scheduling URL if desired.
- The free starter ZIP is included in downloads/. Paid product cards are explicitly planned and link to interest inquiries, not checkout. Create and license paid products, configure payment processing and replace links only when available.
- Public labs are reference implementations, not customer case studies. Check repository links, licensing and rights before commercialization.
- No analytics, CRM, tracking or checkout is enabled. Add only with appropriate privacy disclosures.
- Original social preview image retained; regenerate to reflect new positioning if desired.
- Confirm business registration, terms, taxes and contracts before accepting engagements.

## Local preview
Run `python -m http.server 8000` from the site root, then open `http://localhost:8000`.

## Files
- index.html, styles.css, script.js: site and translations.
- downloads/infrastructure-review-starter.zip: actual free starter files.
- docs/percona-lab-reference.md: original lab README moved to avoid filename collision.
- CNAME, robots.txt, sitemap.xml, favicon.svg, social-card.png: retained SEO and deployment assets.
