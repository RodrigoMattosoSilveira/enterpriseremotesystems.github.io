# Enterprise Remote Systems – Minimal Eleventy Setup

Simple bilingual (English / Portuguese) landing page built with Eleventy.

## Structure

```
ers-eleventy/
├── package.json
├── eleventy.config.js
└── src/
    ├── _includes/
    │   └── base.njk          ← shared layout + CSS
    ├── en/
    │   └── index.njk         ← English page (serves at /)
    └── pt/
        └── index.njk         ← Portuguese page (serves at /pt/)
```

## How to run

```bash
cd ers-eleventy
npm install
npm run dev
```

Then open http://localhost:8080

- English: http://localhost:8080/
- Portuguese: http://localhost:8080/pt/

## Build for production

```bash
npm run build
```

The finished site will be in the `_site` folder. Upload the contents of `_site` to any static host (Cloudflare Pages, Netlify, Vercel, GitHub Pages, etc.).

## Notes

- Replace `contact@enterpriseremotesystems.com` with your real email in both `src/en/index.njk` and `src/pt/index.njk`.
- Language switcher links between `/` and `/pt/`.
- No JavaScript required for language switching — each language is a fully static page (better for SEO and accessibility).
- CSS is embedded in the base layout for simplicity. You can move it to a separate file later if you want.
