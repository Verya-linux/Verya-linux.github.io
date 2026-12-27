# Veyra Official Site

The official website for [Veyra](https://github.com/Verya-linux/Veyra) — the
universal Linux application runtime.

Published at <https://verya-linux.github.io/> via GitHub Pages.

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Framework | **SvelteKit 3** + **Svelte 5** (runes) | Small output, fast static prerender, first-class TypeScript |
| Language | **TypeScript** | Type-safe content and components |
| Adapter | **@sveltejs/adapter-static** | Fully static output for GitHub Pages, no server runtime |
| Styling | **Custom CSS** (design tokens, dark/light themes) | No runtime CSS framework, full control over the design |
| i18n | **Custom runes store** (`en` / `ja`) | Two locales, no external i18n dependency |
| Theme | **Custom runes store** (`dark` / `light`) | `prefers-color-scheme` aware, persisted in `localStorage` |
| Animations | CSS keyframes + IntersectionObserver reveal | Respects `prefers-reduced-motion` |
| Hosting | **GitHub Pages** via GitHub Actions | Static, free, no server to operate |

The stack mirrors the sibling [KNOTIA-Site](https://github.com/Keychrom/KNOTIA-Site)
so both sites share conventions and tooling.

---

## Pages

| Path | Content |
|---|---|
| `/` | What Veyra is, design principles, package formats, quick start |
| `/docs/` | Overview, philosophy, comparison with Flatpak / Snap / AppImage, installation on Linux distributions |
| `/developers/` | Building `.vapp` and `.vapply` packages with Veyra-Builder, signing, publishing |

All pages are available in **English** and **日本語** via the header language
toggle.

---

## Development

```bash
npm install
npm run dev        # http://127.0.0.1:4321
npm run check      # svelte-check (0 errors / 0 warnings)
npm run build      # static output in build/
npm run preview    # preview the production build
```

---

## Deployment

The site is deployed to GitHub Pages by
[.github/workflows/deploy.yml](.github/workflows/deploy.yml):

1. Push to `main`
2. The workflow runs `npm ci` → `npm run check` → `npm run build`
3. `build/` is uploaded and deployed to GitHub Pages

`static/.nojekyll` is included so the `_app` directory is served as-is.

The site is served from the domain root (`https://verya-linux.github.io/`), so
`BASE_PATH` is unset. To deploy as a project page, build with
`BASE_PATH=/veyra-site`.

---

## Layout

```
Veyra-site/
├── .github/workflows/deploy.yml
├── LICENSE
├── README.md
├── package.json
├── tsconfig.json
├── vite.config.ts
├── static/
│   ├── .nojekyll
│   ├── favicon.svg
│   ├── robots.txt
│   └── sitemap.xml
└── src/
    ├── app.css
    ├── app.d.ts
    ├── app.html
    ├── lib/
    │   ├── actions.ts
    │   ├── i18n.svelte.ts
    │   ├── theme.svelte.ts
    │   └── components/
    │       ├── CodeBlock.svelte
    │       ├── Footer.svelte
    │       ├── Header.svelte
    │       ├── Icon.svelte
    │       ├── Logo.svelte
    │       └── SectionHeading.svelte
    └── routes/
        ├── +error.svelte
        ├── +layout.svelte
        ├── +layout.ts
        ├── +page.svelte
        ├── docs/+page.svelte
        └── developers/+page.svelte
```

---

## License

Apache License 2.0. See [LICENSE](LICENSE).
