# Repository Guidelines

## Project Structure

This is a static portfolio built with Astro, plain CSS, and Markdown. Edit the homepage in `src/pages/index.astro` and the Writing page in `src/pages/writing/index.astro`. Shared navigation and metadata live in `src/layouts/Site.astro`. The article layout is `src/layouts/Article.astro`, and responsive styles and design tokens live in `src/styles/site.css`.

Keep unpublished articles in `drafts/`. To publish a local article, move its Markdown file into `src/pages/writing/` and link to it from the Writing page. The résumé PDF lives in `public/` and is copied to the published site as-is.

## Build, Test, and Development

Use a supported even-numbered Node.js release, version 22.12 or newer.

- `npm ci` installs dependencies from the lockfile.
- `npm run dev` starts Astro’s development server.
- `npm run build` generates the static site in `dist/`.
- `npm run preview` serves the production build locally after a build.

## Coding Style and Naming

Use two-space indentation in Astro templates and multiline CSS. Follow the existing Astro frontmatter style with single-quoted imports. Use PascalCase for layout filenames and kebab-case for article filenames and multiword CSS classes. Reuse the shared layouts and CSS custom properties. The project defines no lint or formatting scripts.

## Testing Guidelines

The project has no automated test suite or coverage threshold. Run the build and preview the affected pages at narrow and wide viewport widths. Check keyboard focus for changed navigation and verify any links you touched, including the résumé and Medium links when relevant. For article changes, verify the published route and its link from the Writing page.

## Commits and Pull Requests

Use a short, imperative commit subject such as `Update résumé download`. In the pull request, summarize the change, record what you verified, and link any related issue. Include screenshots for visible changes. Keep generated output and dependencies out of commits, consistent with `.gitignore`.
