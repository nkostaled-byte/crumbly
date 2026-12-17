# Crumbly — Small-batch cookies

Single-page site for Crumbly, a small-batch cookie bakery. One self-contained `index.html` (inline CSS and vanilla JavaScript, no build step) with local assets, self-hosted fonts and motion.

**Live:** https://crumbly.mygrafixmedia.com/

Deploys automatically on every push to `main` via Cloudflare Pages (GitHub integration, no build step).

## Local preview

Serve this folder with any static file server, then open the URL it prints:

```bash
npx serve .
```

## Structure

- `index.html` — markup, styles and scripts
- `assets/heroes/` — cookie stack cut-outs for each flavour
- `assets/pieces/` — floating cookie pieces
- `assets/mascot/` — the Crumbly cookie mascot
- `assets/packaging/` — the Crumbly cookie box
- `assets/fonts/` — Poppins and Baloo 2 (latin WOFF2)
- `assets/og-image.png` — Open Graph / social preview (1200 × 630)
- Site images ship as compressed WebP (about 1.6 MB total, down from 12.5 MB of PNG) with the original PNGs kept as automatic fallbacks if a browser can't load WebP.

## Features

- Manual flavour slideshow (tabs, arrows, keyboard, swipe — no autoplay) with a 970 ms measured panel-wipe transition
- Scroll parallax on the hero; the giant flavour word rises fastest
- Flavour cards, story with scroll-linked word reveal and count-up stats, kitchen steps, box section, wholesale CTA and footer
- Basket drawer: add boxes from the flavour cards, change quantities, keep them across visits in localStorage, then email the order to hello@crumbly.co
- Floating header after the hero, full-screen mobile menu, responsive layouts, reduced-motion support
- Open Graph and Twitter card metadata
