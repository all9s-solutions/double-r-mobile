# Double R Mobile Welding & Equipment Services Website

Static multi-page business website for Double R Mobile Welding & Equipment Services, LLC. The site is designed for GitHub Pages and uses plain HTML, CSS, and minimal vanilla JavaScript.

## Verified Client Details

- Business name: Double R Mobile Welding & Equipment Services, LLC
- Phone: 573-536-1157
- Email: rusty@doublermobileservices.com
- Location: Fulton, MO 65251
- Service area: Mid-Missouri
- Hours: Always open
- Category: Contractor
- Credentials: Insured and AWS/NCCER Certified
- Minimum: 3-hour minimum
- Domain: https://doublermobileservices.com

## Site Structure

- `index.html` - homepage
- `services.html` - commercial, agricultural, cleanup, and small excavation services
- `faq.html` - frequently asked questions
- `gallery.html` - project photo gallery
- `about.html` - business background and owner information
- `contact.html` - phone, email, Facebook, location, hours, and service area
- `404.html` - GitHub Pages custom not-found page

## Project Layout

```text
assets/
  css/
    reset.css
    variables.css
    main.css
    responsive.css
  js/
    main.js
  images/
    about/
    certifications/
    gallery/
    hero/
    logo/
    screenshots/
    services/
    image-inventory.md
  icons/
```

## Technical Notes

- No React, Next.js, backend, database, package manager, or build system.
- GitHub Pages is supported by the root HTML files and `.nojekyll`.
- Navigation uses relative links so the site can run locally and on GitHub Pages.
- The contact page does not include a form. Phone, email, and Facebook links are direct contact options.
- The homepage includes LocalBusiness JSON-LD structured data.
- Public pages include title, description, author, canonical, Open Graph, Twitter card, favicon, and app icon metadata.
- `robots.txt` points to `sitemap.xml`.
- `sitemap.xml` lists the public production pages.

## Local Preview

Run a simple static server from the repository root, then open the local address in a browser.

Current local preview URL used during development:

```text
http://127.0.0.1:8000/index.html
```

## External Profiles

The footer links to:

- Google: https://maps.app.goo.gl/YnAdm6a356gj5R4U6
- Facebook: https://www.facebook.com/DoubleRMobileServices
- BBB: https://www.bbb.org/us/mo/fulton/profile/welding/double-r-mobile-welding-and-equipment-services-llc-0734-1000051744
- Yelp: https://www.yelp.com/biz/double-r-mobile-welding-and-equipment-services-fulton?osq=Land+Clearing&override_cta=Request+pricing+%26+availability

## Remaining Client Confirmation

- Confirm whether the business wants a street address published beyond Fulton, MO 65251.
- Confirm payment methods and payment terms, or remove the payment-method FAQ before launch.
- Final visual review on mobile, tablet, laptop, and desktop.

## Cleanup Candidates After Approval

- `_client-source/`
- `assets/images/screenshots/`
- `assets/images/image-inventory.md`
- Any unused gallery or service images kept only for review/reference
