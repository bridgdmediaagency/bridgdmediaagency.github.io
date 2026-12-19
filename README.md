# Bridgd Media Agency — Website

Bridging Ideas. Building Brands.

Live: https://bridgdmediaagency.github.io/bridgd-website/

A one-page, fully animated agency website: logo-film hero, smooth scrolling, scroll-driven and ambient animations, service panel, stacking process cards, work grid, contact form (opens an email to the agency).

## Files
- `index.html` — the whole site (HTML, CSS and JS in one file)
- `assets/logo-intro.mp4`, `assets/intro-poster.jpg` — logo animation film (hero background) and its poster
- `assets/bridgd-logo-white.svg` — vector logo used in the header and footer (made from `Logo size.ai`)
- `assets/favicon.png` — browser tab icon
- `assets/js/` — GSAP, ScrollTrigger and Lenis, bundled locally (no CDN)
- `brand/` — transparent logo pack: white and maroon, SVG and PNG

## Tracking
- Google Tag Manager: `GTM-T7K5KPXL`
- Google Analytics 4: `G-HSKHH2H799` (loaded directly in `index.html`; do not add the same GA4 tag inside GTM or pageviews count twice)

## Contact details used on the site
- Email: bridgdmediaagency@gmail.com
- Instagram: instagram.com/bridgdmedia · Facebook: facebook.com/Bridgdmediaagency · LinkedIn: linkedin.com/company/bridgdmediaagency
- No phone number or WhatsApp is shown (removed on request).

## Fonts
Free lookalikes are used: General Sans (Aeonik style), Instrument Serif (Addington style), Helvetica Neue in the body stack. If licensed Aeonik / Addington CF files are added, the font stack already lists them first (`--display`, `--serif` in `index.html`).

## Publishing
GitHub Pages, branch `main`, folder `/ (root)`. Every push to `main` goes live in about a minute (hard refresh to skip the browser cache).

## Before sending to clients
- Replace the four stock photos in **Selected Work** (Unsplash placeholders) with real Bridgd projects.
