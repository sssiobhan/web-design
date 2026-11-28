# Generic Responsive Website Template

A starter website, ready to copy and build from. Solid, plain HTML and CSS —
no frameworks, no JavaScript needed. Works on the school server and GitHub Pages.

## Where it lives

`~/workspace/education/web-development/generic-responsive-template/`

- `index.html` — the whole page: header, hero, about, three cards, gallery, contact, footer with Credits.
- `style.css` — all the styling. Colors and fonts live in one place at the top (`:root`), so change them once and the whole site follows.
- `images/` — three of your own photos, already in place with their credit lines.

## How to use it

1. Copy this whole folder and rename the copy for your new site.
2. In `index.html`, replace the placeholder text (site name, headings, paragraphs, email) with your own words. Anything that says "Your" or "Replace" is a placeholder.
3. Swap the images in `images/` for your own. Keep each photo's credit line with it — see `credits.txt` in the saved images folder.
4. To change the look, edit only the `:root` block at the top of `style.css` (colors, fonts, widths). Nothing else needs touching.
5. Validate the HTML and CSS (W3C validators, zero errors/warnings) and screenshot both before you upload or submit, the same as the bird site.

## What is built in

- Responsive, mobile-first, 4 breakpoints: base, 600px, 900px, 1200px.
- Semantic HTML: header, nav, main, sections, footer, headings in order.
- Accessibility: skip link, alt text on every image, visible keyboard focus, labeled navigation.
- Photo credits: every gallery photo has its credit line underneath, plus a Credits section in the footer. This is the automatic part — the credit travels with the photo because it is written in the same figure as the image.
- Print styles: clean black-on-white print, navigation and buttons hidden.
- The site works with images turned off and with no JavaScript at all.

## Photo credits

Photos in this template are Siobhan's own photographs. The full credit list lives in
`~/workspace/user/media_library/saved images/credits.txt` — when you add a new photo
to a site, add its line there first, then copy the line into the site with the photo.
