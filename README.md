# ParsaPyth 2.0

Bilingual personal brand and developer portfolio built with Astro, TypeScript, and Markdown/MDX.

## Requirements

- Node.js 20.3+ (Node.js 22 LTS recommended)
- npm

## Local development

```bash
npm install
npm run dev
```

## Production build

```bash
npm run check
npm run build
npm run preview
```

The static site is generated in `dist/`.

## Cloudflare Workers deployment

The repository includes `wrangler.jsonc` configured to serve the generated `dist/` directory as static assets.

```bash
npm run build
npx wrangler deploy
```

Authenticate with Cloudflare before deploying:

```bash
npx wrangler login
```

## Content

- Projects: `src/data/projects.ts`
- Skills: `src/data/skills.ts`
- Experience: `src/data/experience.ts`
- Translations: `src/i18n/translations.ts`
- Blog: `src/content/blog/`

Blog posts use Markdown frontmatter:

```yaml
---
title: "Article title"
description: "Short summary"
pubDate: 2026-12-28
lang: en
tags: ["programming"]
draft: true
---
```

Set `draft: false` to publish a post.

## Personalization checklist

Before publishing, replace the clearly marked sample/placeholder content:
- Confirm the biography and professional title.
- Add verified projects, repository links, screenshots, and demos.
- Add real skills and experience only.
- Add a real PDF at `public/resume/parsa-cv.pdf`.
- Add working email, Telegram, and other social profile URLs.
- Set the canonical production domain in `astro.config.mjs`.
- Review both Persian and English copy.

## Contact form

The form is intentionally frontend-only in this starter. It validates input and opens the visitor's email client with a prefilled message. For reliable server-side delivery, connect a form provider or implement a protected API endpoint before production.

## Notes

This is a clean Astro implementation scaffold. It does not modify the GitHub repository or deploy itself.
