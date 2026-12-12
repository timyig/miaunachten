# Miaunachten 🐾

Weihnachtspost von Keks & Chini – a small static Christmas card built with [Astro](https://astro.build) and deployed to GitHub Pages.

Live: https://timyig.github.io/miaunachten/

## Development

```sh
npm install
npm run dev      # local dev server
npm run build    # static build into dist/
npm run preview  # serve the build locally
```

Pushing to `main` deploys automatically via `.github/workflows/deploy.yml`.

## Structure

- `src/pages/index.astro` – the card (cover, letter, and album panels, switched by URL hash)
- `src/styles/global.css` – all styles
- `src/assets/` – textures and the portrait illustration (fingerprinted at build time)
- `public/favicon.svg` – favicon

## Adding the selfie

The album entry for 12. Dezember 2026 shows a "Foto folgt" placeholder. Save the photo as
`src/assets/selfie.jpg` (or `.jpeg`, `.png`, `.webp`, `.avif`) and push to `main`. The build
replaces the placeholder and resizes the photo automatically.
