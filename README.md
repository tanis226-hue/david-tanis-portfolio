# David Tanis · Portfolio

This site contains David’s personal portfolio and project pages. It has its own repository and Netlify project.

The public address is `https://david-tanis.netlify.app`. Keep the site setting in `astro.config.mjs`, the sitemap in `public/robots.txt`, the résumé and `public/_redirects` in sync. The former ZLDA subdomain redirects to the corresponding page.

## Stack

Astro 5 (static) + Tailwind via PostCSS + self-hosted Archivo / Schibsted Grotesk. Same toolchain as the ZLDA site so deploys behave identically. No adapter, no SSR, no database.

```
npm install
npm run dev      # localhost:4321
npm run build    # -> dist/
```

## Deploy

Netlify, build `npm run build`, publish `dist`. Config is in `netlify.toml`.

## Editing

Edit the profile in `src/components/Introduction.astro`, featured work in `SelectedProjects.astro` and open source in `PublicProjects.astro`. The experience and writing sections live in `src/pages/index.astro`. Individual project pages are in `src/pages/work/`.

## Claims policy

Every fact on this site traces to David's current resume. Figures appear only if they are on the resume and David has cleared them for the public site.
