# LeFlux Docs

Static documentation site served at https://leflux.ai/docs/.

Built with [Astro](https://astro.build/) + [Starlight](https://starlight.astro.build/).

## Local development

```bash
cd docs-site
npm install
npm run dev
# → http://localhost:4321/docs/
```

Edit any `.md` or `.mdx` file under `src/content/docs/`. Astro reloads the page automatically.

## Build + preview

```bash
npm run build      # → dist/
npm run preview    # serve dist/ at http://localhost:4321/docs/
```

## Project layout

```
docs-site/
├── astro.config.mjs         # Astro + Starlight config (sidebar, theme, etc)
├── src/
│   ├── assets/              # SVG logos, images
│   ├── content/
│   │   ├── config.ts        # collection schema
│   │   └── docs/            # all the actual docs
│   │       ├── index.mdx    # landing
│   │       ├── getting-started/
│   │       ├── install/
│   │       ├── config/
│   │       ├── features/
│   │       ├── advanced/
│   │       ├── api/
│   │       ├── troubleshoot/
│   │       └── changelog.md
│   └── styles/
│       └── custom.css       # brand theme overlay on Starlight defaults
└── public/
    └── favicon.svg
```

## Adding a new doc

1. Create `src/content/docs/<section>/<slug>.md`:
   ```md
   ---
   title: Your title
   description: One-line description for SEO + meta tags.
   ---

   Content.
   ```
2. Add to the sidebar in `astro.config.mjs` under the appropriate section.
3. `npm run dev` to preview.
4. Commit + push. CI auto-builds + deploys to `/docs/<section>/<slug>/`.

## Deploy

The workflow at `.github/workflows/deploy.yml` runs on every push to `main`. It installs dependencies, runs `npm run build`, and publishes the static output. No manual step is needed.

## Theme

The LeFlux orange brand theme is applied via `src/styles/custom.css`. It overrides Starlight's accent colors and styles the header and active sidebar item.

Dark + light mode automatic via Starlight's built-in theme switcher (top right).

## Search

Powered by [Pagefind](https://pagefind.app/), generated at build time across the docs. The search window opens with `Cmd-K` or `Ctrl-K`.
