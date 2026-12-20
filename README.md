# Ayaan Khan — Portfolio

A responsive monochrome portfolio with a modular futuristic architectural backdrop, a particle portrait, section navigation, project showcase, and résumé download.

## Run locally

Open `index.html` in a browser, or start a static server from this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

Upload the complete folder to Vercel, Netlify, or GitHub Pages. Keep the `assets` folder and `Ayaan_Khan_Resume.pdf` beside `index.html`.

## Included assets

- `assets/generated-orbital-architecture.webp` — generated monochrome orbital architecture background used across the page.
- `assets/generated-modular-architecture.webp` — second generated modular-architecture image used behind the CascadeX project visual.
- `assets/portrait.webp` — portrait used by the particle treatment and image fallback.
- `assets/orbital-modular-background.webp` — previous abstract orbital background retained as a backup.
- `assets/ambient-architecture-original.webp` — original uploaded background retained as a backup.
- `Ayaan_Khan_Resume.pdf` — résumé download.

## Motion and interaction

- **GSAP + ScrollTrigger** — hero entrance, scroll reveals, parallax and section motion.
- **Lenis** — smooth scrolling, synchronized with GSAP when its CDN is available.
- **Three.js** — subtle full-screen shader atmosphere, with a static background fallback.
- **Anime.js** — availability pulse and once-only stat count-ups.
- **CSS** — hover states, chess-board drift, responsive transitions and reduced-motion fallbacks.

The top reading-progress rail is deliberately independent of the portrait canvas and animation libraries. It reads Lenis progress when available and falls back to native browser scrolling, so the bar can still work when an optional library or the portrait canvas cannot initialize. It also refreshes when the page size changes and exposes its value to assistive technology.

Motion respects `prefers-reduced-motion`. Google Fonts and animation libraries are loaded from public CDNs; the site retains its static visual layout if optional animation libraries are unavailable.


## Portrait rendering
- The original portrait asset is bundled at `assets/portrait.webp`.
- The hero shows the photograph as the primary image, with a lower-density, higher-contrast particle layer over it.
- If canvas rendering is unavailable, the photograph remains visible as a graceful fallback.


## Portrait opacity
- The right-side portrait is intentionally subtle: 46% opacity on desktop and 40% on smaller screens, with the particle treatment retained above it.
