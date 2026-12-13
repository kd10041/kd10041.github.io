# Kumar Divyanshu · Portfolio

A static portfolio using Astro, plain CSS, and Markdown.

## Run locally

Use Node.js 22.12 or newer on a supported even-numbered release.

```sh
npm ci
npm run dev
```

Use `npm run build` to generate `dist/` and `npm run preview` to check the production build locally.

## Edit the site

- `src/pages/index.astro` contains the homepage.
- `src/pages/writing/` contains the writing index and Markdown articles.
- `src/layouts/Site.astro` contains shared navigation and page metadata.
- `src/styles/site.css` contains the responsive layout and design tokens.

The Writing page links to Medium. The starter article in `drafts/` is outside the published routes. To publish a local article, move its Markdown file to `src/pages/writing/` and add a link on the Writing page. Replace the PDF in `public/` to update the résumé and edit the homepage to change the contact links.
