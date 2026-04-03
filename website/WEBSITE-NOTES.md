# Website Technical Notes

## Stack
- **Framework:** Static HTML + CSS (no build step)
- **Hosting:** Vercel
- **Domain DNS:** Cloudflare
- **Fonts:** Google Fonts (DM Sans + DM Serif Display)

## URLs
- Production: https://pointsandpacifiers.com
- Also: https://www.pointsandpacifiers.com
- Vercel project: `points-pacifiers-site` under `brad-6384s-projects`

## Domain Config (Cloudflare)
- A record: `@` → `76.76.21.21` (DNS only, gray cloud)
- CNAME: `www` → `cname.vercel-dns.com` (DNS only, gray cloud)

## Email
- `hello@pointsandpacifiers.com` → forwards to Hailey's Gmail (Cloudflare Email Routing)

## Deploy Workflow
The website source is deployed via Vercel CLI:
```bash
cd projects/points-pacifiers-site
vercel --prod
```

## Pages
- `index.html` — Main landing page (all sections)
- `privacy.html` — Privacy Policy
- `terms.html` — Terms of Service
- `affiliate-disclosure.html` — Affiliate Disclosure (FTC compliance)

## Creative Assets (in `creative-assets/` folder)
- `points-pacifiers-logo-ampersand-cuter-v1.png` — Current header logo
- `hailey-avatar-cartoon-v1.png` — Hailey's cartoon avatar (About section)
- `points-pacifiers-hero-toddler-passport.png` — Hero section image
- `points-pacifiers-family-airport.png` — Family airport illustration
- `points-pacifiers-points-diagram.png` — Points flywheel diagram

## Verification Tags
- Impact.com: `<meta name="impact-site-verification" value="92361cae-875c-4218-b7fd-9d37b7440348">`

## Color Palette
- Pink light: #F8E8EE
- Rose: #D4A5A5
- Gold light: #F5C6AA
- Dark: #1A1A2E
- White: #FEFEFE

## Design Notes
- Header logo: 80px height
- Responsive breakpoints: 1024px, 640px
- Newsletter CTA sections use pink-to-gold gradients
- Soft, warm aesthetic — not corporate
