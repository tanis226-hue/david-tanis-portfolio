# tanis.zldagroup.com

Personal one-page site. Separate from the ZLDA marketing site by design: ZLDA sells the company, this sells the individual. Separate repo, separate deploy, no shared code.

**Domain:** `tanis.zldagroup.com`. `davidtanis.com` is owned by the New York Times chef and author of the same name and is not obtainable. If this ever moves to its own apex domain, change `site` in `astro.config.mjs` and the `Sitemap:` line in `public/robots.txt` together, and add a redirect so existing links keep resolving.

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

Content lives in the frontmatter of [`src/pages/index.astro`](src/pages/index.astro): `work`, `experience` and `essays` are plain arrays. Design tokens (color, dark mode) are CSS variables at the top of [`src/styles/global.css`](src/styles/global.css).

## Claims policy

Every fact on this site traces to David's current resume. Figures appear only if they are on the resume and David has cleared them for the public site.
