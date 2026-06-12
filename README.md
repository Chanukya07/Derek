# Derek — The Smart Ring for Kids

> **"The first AI that understands your kid."**

A cinematic, keynote-grade product experience for **Derek**, a fictional smart
ring for kids (ages 4–14): Guardian AI, live location with safe zones, health
sensing, one-squeeze SOS, 120-language Language Buddy and a 72-hour battery.

Built as a single continuous scroll in five acts — loader, reveal,
understanding, proof, desire, commitment — with real-time 3D, scroll-driven
assembly/exploded views, an AI brain visualization, a live customization
studio and a preorder flow.

## Stack

Next.js 15 · React 19 · TypeScript · Tailwind CSS v4 · Framer Motion ·
GSAP + ScrollTrigger + SplitText · Three.js · React Three Fiber + drei ·
Lenis smooth scroll · shadcn/ui conventions · Zustand · Lucide.

## Run it

```bash
npm install
npm run dev        # http://localhost:3000
npm run build      # production build (fully static)
npm run typecheck
```

## Documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — user journey, site map,
  component tree, state plan, animation architecture, performance/SEO/a11y
  strategies, folder structure.
- [`docs/DESIGN-SYSTEM.md`](docs/DESIGN-SYSTEM.md) — color, type, spacing,
  motion and material tokens, with rationale.

## Highlights

- **Procedural everything** — the ring is generated geometry, the lighting is
  an in-scene softbox rig, the "videos" are canvas-synthesized films, the
  ambient sound is WebAudio. Zero binary assets, zero external fetches.
- **Scroll as the state machine** — ScrollTrigger writes to refs; R3F reads
  them in `useFrame`. 60fps with no React re-renders on scroll.
- **Honest by design** — reduced-motion users get the full story statically;
  the checkout says out loud that it's a concept.
- **Easter eggs** — try the Konami code, type `derek`, or press D three times.
