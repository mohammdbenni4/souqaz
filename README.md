# Souq AZ — Coming Soon

Single-screen teaser page for **سوق AZ**, a classified-ads platform (إعلانات مبوّبة).
Arabic, RTL, one banner, no countdown — just the mark, the promise, and a way to reach you.

## Run

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # static output in dist/
npm run preview
```

`dist/` is plain static files — drop it on any host (Netlify, Vercel, Cloudflare Pages, nginx).

## Editing the things you'll actually want to change

| What | Where |
| --- | --- |
| WhatsApp number & pre-filled message | [src/config.js](src/config.js) |
| Owner credit in the footer | [src/config.js](src/config.js) (`OWNER`) |
| Teasing phrases that cycle | [src/lib/Teasers.svelte](src/lib/Teasers.svelte) (`phrases`) |
| Headline / subtitle | [src/App.svelte](src/App.svelte) (`.banner`) |
| Brand colours, fonts, motion easings | [src/app.css](src/app.css) (`:root`) |
| Page title, description, OG tags, favicon | [index.html](index.html) |

## The scene

The banner is a stack of composited layers inside one `.stage`
([src/App.svelte](src/App.svelte)):

```
grain / vignette / scrim      ← keeps the centre readable
particles                     ← drifting warm motes
floor + horizon               ← reflected glow along the seam
AdWall                        ← curved wall of lit listing cards
rays + skyglow                ← the soft orange light source
```

**[AdWall.svelte](src/lib/AdWall.svelte)** is the centrepiece. Cards sit on a
cylinder whose centre of curvature is near the camera — `rotateY(θ)
translateZ(-R)` puts each card at depth `R·cosθ` and angles it back toward the
middle, so the arc is *concave*: outer panels come forward and wrap around the
viewer. Moving the pointer shifts `perspective-origin`, which parallaxes the arc
in true 3D rather than faking it with a translate.

**[Logo.svelte](src/lib/Logo.svelte)** is the Souq AZ mark rebuilt as SVG so it
can draw itself in and sit on a dark background. If you'd rather use the original
asset, replace the markup inside `<svg>` — nothing else depends on it.

Colours come straight off the logo: deep navy `#2B4272` for depth, signal orange
`#EA7A2C` used sparingly and mostly *as light* (glows, the horizon seam, the
price chips) rather than as flat fill.

## Notes

- Arabic is cursive, so the headline animates as a whole word — never split
  per-letter, which would break the joins.
- Every animation is `transform`/`opacity` where it can be; the intro deliberately
  avoids a full-viewport blur.
- `prefers-reduced-motion: reduce` is honoured throughout — the page settles
  straight to its final state, particles and sweeps are dropped.
