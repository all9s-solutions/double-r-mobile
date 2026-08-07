# Double R Mobile Welding & Equipment Services Website

Static multi-page business website for Double R Mobile Welding & Equipment Services, LLC. The site is designed for GitHub Pages and uses semantic HTML, CSS, and minimal vanilla JavaScript.

## Verified Client Content

Authoritative content came from the supplied Facebook Business Page screenshots and project photographs.

Verified details currently used:

- Business name: Double R Mobile Welding & Equipment Services, LLC
- Phone: 573-536-1157
- Email: rusty@doublermobileservices.com
- Location: Fulton, MO 65251
- Service area: Serving Mid-Missouri
- Hours: Always open
- Category: Contractor
- Credentials: Insured and AWS/NCCER Certified
- Service wording: reliable, fast, affordable, fully mobile, 3-hour minimum

## Architecture

- No React, Next.js, backend, database, or build system.
- Pages are plain HTML documents in the repository root.
- Shared CSS lives in `assets/css/`.
- Shared JavaScript lives in `assets/js/`.
- Images and icons live under `assets/images/` and `assets/icons/`.

## Pages

- `index.html` - homepage and conversion overview
- `about.html` - company overview
- `services.html` - agricultural, commercial, repair, cleanup, and small excavation services
- `faq.html` - source-backed FAQ
- `gallery.html` - responsive project photo gallery
- `contact.html` - contact details and static form markup
- `privacy.html` - privacy and accessibility placeholder page
- `404.html` - GitHub Pages custom not-found page

Careers pages are intentionally omitted because no client recruitment requirement or job-opening information exists yet.

## Directory Structure

```text
assets/
  css/
    reset.css
    variables.css
    main.css
    responsive.css
  js/
    main.js
    forms.js
  images/
    about/
    gallery/
    hero/
    logo/
    projects/
    screenshots/
    services/
    image-inventory.md
  icons/
```

## Local Preview

Open `index.html` directly in a browser, or run a simple local static server from the repository root and visit the printed local address.

## GitHub Pages Deployment

1. Push this repository to GitHub.
2. In the repository settings, enable GitHub Pages.
3. Choose the branch and root folder as the publishing source.
4. After publishing, replace every `https://doublermobileservices.com` placeholder with the final production URL.

Relative links are used for navigation so the site can work under a repository subpath during initial GitHub Pages deployment.

## Image Inventory

The master image reference is `assets/images/image-inventory.md`. It lists every renamed project/brand image, the original Facebook filename, a short description, and where the image is used.

## Favicon and Logo

The favicon and touch icon were generated from the supplied RR logo image:

- `favicon.ico`
- `assets/icons/favicon.png`
- `assets/icons/apple-touch-icon.png`
- `assets/images/logo/double-r-logo.jpg`

## Contact Form Status

The form in `contact.html` is static and does not submit anywhere yet. Before production, connect it to a selected provider such as Formspree, Basin, Web3Forms, Netlify Forms if hosting changes, or another approved service. Do not add a fake endpoint.

## SEO Files

- `robots.txt` allows normal crawling and includes a placeholder sitemap URL.
- `sitemap.xml` lists the public production-facing pages.
- Each public page includes a title, meta description, canonical URL placeholder, and Open Graph metadata where appropriate.

Replace `https://doublermobileservices.com` in:

- HTML canonical tags
- HTML Open Graph URLs
- `robots.txt`
- `sitemap.xml`

## Remaining TODO Items Before Production

- Confirm final production domain.
- Confirm whether the business wants a street address published beyond Fulton, MO 65251.
- Confirm quote workflow and preferred photo-submission process.
- Confirm payment methods and payment terms.
- Approve privacy and accessibility policy language.
- Choose and connect a static form provider.

## Production Checklist

- Confirm every navigation and CTA link.
- Confirm form integration and policy disclosure.
- Replace placeholder domain in SEO files.
- Review mobile, tablet, laptop, and desktop layouts.
- Verify no copyrighted reference-site text, images, logo, or source code has been copied.
