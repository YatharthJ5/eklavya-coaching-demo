# Eklavya Coaching Classes — Website

A premium, fully responsive, single-page website for a coaching institute,
built with plain HTML5, CSS3 and vanilla JavaScript (no frameworks).

## Folder Structure

```
index.html          Main page (all sections)
style.css            All styling (design tokens, layout, components, responsive rules)
script.js             All interactivity (nav, slider, accordion, counters, form validation)
assets/
  images/            Add real photographs here (see README.txt inside)
  icons/             favicon.svg and any additional icon assets
```

## Sections Included

1. Sticky navbar with mobile hamburger menu
2. Hero with animated SVG background, stats counters, Call/WhatsApp/CTA buttons
3. Why Choose Us (6 feature cards)
4. Courses (Class 9–12, CUET, JEE Foundation, NEET Foundation, Scholarship Test)
5. Results (topper cards + stat banner)
6. Testimonials slider (auto-playing, with dot navigation)
7. Faculty cards
8. Gallery (CSS masonry layout)
9. Admission Process (3-step flow)
10. FAQ accordion
11. Contact section with inquiry form + validation
12. Footer with quick links, newsletter signup and social icons
13. Floating WhatsApp button, Back-to-top button, scroll progress bar

## How to Use

Simply open `index.html` in any modern browser — no build step or server
required. All fonts are loaded from Google Fonts (Poppins) via CDN, so an
internet connection is needed for the exact font to render (a system
sans-serif fallback is used otherwise).

## Customising

- **Colors / fonts**: edit the `:root` custom properties at the top of `style.css`.
- **Copy**: all text lives directly in `index.html` — no CMS or data file needed.
- **Photos**: replace the placeholder `<div>` elements (see `assets/images/README.txt`)
  with real `<img>` tags once photography is available.
- **Phone/WhatsApp/Email**: update the `tel:`, `wa.me` and `mailto:` links in
  the header, hero, floating button and contact section.

## Accessibility & Performance Notes

- Semantic HTML5 landmarks (`header`, `main`, `section`, `footer`, `nav`)
- Skip-to-content link, visible focus states, `aria-label`s on icon-only buttons
- `prefers-reduced-motion` respected — animations disable automatically
- No external JS libraries — fast first paint, minimal payload
- Fully responsive from 320px mobile up to large desktop screens
