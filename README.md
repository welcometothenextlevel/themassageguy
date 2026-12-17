# My Massage Guy — mymassageguy.com.au

Marketing site for My Massage Guy (Troy Petersen) — remedial massage, relaxation massage,
sports taping and dry needling in Albury, with mobile appointments across Albury, Wodonga, Wangaratta
and surrounding areas.

Static site — no build step, no dependencies. Open `index.html` or serve the folder.

```bash
python3 -m http.server 8000
```

## Structure

```
index.html            main page (hero, services, pricing, mobile area, about, FAQ, booking)
remedial-massage-albury.html     one page per service, linked without the .html
relaxation-massage-albury.html
sports-taping-albury.html
dry-needling-albury.html
robots.txt            crawler access rules and sitemap location
sitemap.xml           canonical URL submitted to search engines
assets/css/style.css  all styles, mobile-first breakpoints at 1080 / 960 / 620px
assets/js/main.js     sticky header, mobile menu, services dropdown, scroll reveals, FAQ accordion, booking form
assets/img/           logo lockup, logo mark, favicon, Troy's portrait (cropped to its ring), treatment room
                      photos (1600px plus a -1080 version for phones) and the social share image
```

## Business details baked into the site

| | |
|---|---|
| Phone | 0437 679 615 |
| Email | troy@mymassageguy.com.au |
| Hours | Monday – Friday, 9am – 5pm |
| Remedial | $120 / 60 min · $75 / 30 min |
| Relaxation | $120 / 60 min |
| Sports taping | price on enquiry |
| Dry needling | $120 / 60 min · $75 / 30 min (shoulders, arms, back, legs) |
| Clinic | 1 Hayden Way, Glenroy NSW 2640 |
| Mobile | Albury, Wodonga, Wangaratta and surrounds |

## Notes

- The header, footer and booking form are repeated in all five HTML files, so a change to a
  price, phone number or menu item has to be made in each of them.
- When `style.css` or `main.js` changes, raise the `?v=` number in all five files so returning
  visitors don't get the old copy.
- The booking form has no backend: it opens the visitor's mail client with the enquiry
  pre-filled and addressed to `troy@mymassageguy.com.au`. Swapping in a form service
  (Formspree, Netlify Forms, etc.) is a one-line change in `assets/js/main.js`.
- Structured data (`schema.org/HealthAndBeautyBusiness`) is in the `<head>` for local SEO,
  including the clinic address, service areas, opening hours and service catalogue.
- After deployment, submit `https://mymassageguy.com.au/sitemap.xml` in Google Search Console.
- Both `https://mymassageguy.com.au/` and `https://www.mymassageguy.com.au/` should resolve to
  the same site, with one version redirecting permanently to the canonical non-`www` URL.
- Fonts are loaded from Google Fonts (Barlow Condensed + Inter).
