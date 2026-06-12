# DEREK — Architecture Document

> **Derek** — the smart ring for kids. *"The first AI that understands your kid."*
>
> A single-page cinematic product experience built to keynote standards: scroll-driven
> storytelling, real-time 3D, and a design language that feels premium to parents and
> magical to kids.

This document is the pre-implementation blueprint required before any code:
user journey, site map, component tree, state plan, animation architecture,
performance strategy, SEO strategy, accessibility strategy, design tokens, and
folder structure. The companion document is [`DESIGN-SYSTEM.md`](./DESIGN-SYSTEM.md).

---

## 1. User Journey

The visitor is treated as an audience member at a product launch, not a browser
of a webpage. The journey is a five-act narrative mapped onto a single scroll.

| Act | Emotion | Sections | What happens |
|-----|---------|----------|--------------|
| **0 · Anticipation** | Curiosity | Cinematic Loader | Derek OS boot sequence, logo reveal, percentage counter, sound opt-in. The wait *is* the trailer. |
| **I · Reveal** | Awe | Hero, Product Reveal | The ring emerges from darkness. Massive typography. Scroll begins the assembly: the ring rotates, parts converge, the halo ignites. |
| **II · Understanding** | Trust | 3D Showcase, Story (5 chapters), Feature Demos | Inspect the hardware from every angle. Learn how Derek's AI works through the chapters: Awareness → Memory → Context → Intelligence → Future. See the five features demonstrated with live UI mockups. |
| **III · Proof** | Confidence | Exploded View, Neural Brain, Comparison, Performance | Look inside the device. Watch data flow through the Guardian AI. See Derek beat phones, smartwatches and GPS trackers. Hard numbers animate in. |
| **IV · Desire** | Ownership | Customization Studio, Video Gallery, Testimonials | Make it *theirs*: material, halo color, size, accessories — the 3D model responds instantly. Hear from real families in a floating 3D space. |
| **V · Commitment** | Action | Roadmap, Preorder, Footer | See the future Derek is building toward, configure a reservation, and commit. Checkout feels like unboxing in reverse. |

**Key journey rules**

- Every scroll reveals something new; no dead zones longer than 60vh.
- Every animation carries meaning (assembly = engineering care; particles = data; glow = presence).
- A persistent nav lets impatient parents jump straight to Preorder — the story never holds the user hostage.
- Easter eggs (Konami code, typing `derek`, dev mode) reward exploration — kids love secrets, so the site has some.

---

## 2. Site Map

Single-route cinematic experience (`/`) with deep-linkable section anchors —
the structure of a keynote, the addressability of a website.

```
/
├── #hero            Meet Derek
├── #reveal          Scroll-driven product assembly
├── #showcase        Interactive 3D showcase (materials, orbit)
├── #story           The AI story — 5 chapters
├── #features        Feature demonstrations (5)
├── #inside          Exploded view
├── #brain           Guardian AI neural visualization
├── #compare         Derek vs the alternatives
├── #studio          Customization studio
├── #performance     Numbers that matter
├── #gallery         Film gallery
├── #families        Testimonials (3D space)
├── #roadmap         2026 → 2030
├── #preorder        Reserve Derek
└── footer           Site footer + legal + easter-egg hint

Machine routes:
├── /sitemap.xml     generated (app/sitemap.ts)
├── /robots.txt      generated (app/robots.ts)
├── /manifest.webmanifest  generated (app/manifest.ts)
└── /opengraph-image       generated at build (ImageResponse)
```

---

## 3. Component Tree

```
RootLayout (server)                        — fonts, metadata, JSON-LD
└── Providers (client)
    ├── SmoothScroll (Lenis ⇄ GSAP ticker)
    ├── SoundProvider (WebAudio, lazy AudioContext)
    └── EasterEggs (Konami / "derek" / dev mode listeners)
        └── Page (server shell)
            ├── CinematicLoader            — boot sequence overlay
            ├── Navbar                     — glass nav + scroll progress
            ├── CustomCursor               — desktop only, pointer-fine only
            ├── GrainOverlay               — film grain (CSS, GPU)
            ├── main
            │   ├── Hero
            │   │   ├── CinematicVideo (procedural canvas "film")
            │   │   ├── LightRays / Particles
            │   │   ├── SplitHeadline (GSAP SplitText)
            │   │   └── MagneticButton ×2 + ScrollHint
            │   ├── ProductReveal          — pinned, scrub-driven
            │   │   └── LazyScene → DerekRing (assembly progress)
            │   ├── Showcase3D
            │   │   └── LazyScene → DerekRing + OrbitControls + MaterialSwitcher
            │   ├── Story                  — 5 pinned chapters
            │   │   └── Chapter ×5 (CinematicVideo bg + SplitHeadline)
            │   ├── Features               — 5 demos
            │   │   ├── FeatureNav (sticky)
            │   │   └── FeatureDemo ×5 (animated UI mockups: GuardianChat,
            │   │       LiveMap, HealthRings, SosTimeline, TranslateCards)
            │   ├── ExplodedView           — pinned, scrub explode 0→1
            │   │   └── LazyScene → DerekRing (explode) + ComponentLabels
            │   ├── NeuralBrain
            │   │   └── LazyScene → NeuralNetwork (points/lines/pulses)
            │   ├── Comparison             — animated score cards
            │   ├── Studio                 — configurator
            │   │   ├── LazyScene → DerekRing (live config)
            │   │   └── StudioControls (material/halo/size/accessory/storage)
            │   ├── PerformanceStats       — AnimatedCounter ×4 + BatteryGraph
            │   ├── Gallery                — hover-preview cards + fullscreen Dialog
            │   ├── Testimonials           — CSS-3D parallax cards
            │   ├── Roadmap                — scrub timeline 2026→2030
            │   └── Preorder               — configurator + live pricing + FAQ
            └── Footer

Shared primitives (shadcn-style): Button, Badge, GlassCard, SectionHeading,
AnimatedCounter, Magnetic, TextReveal, CinematicVideo, LazyScene, Dialog.
```

---

## 4. State Management Plan

**Principle: scroll is the primary state machine; React state is for everything else.**

| State | Owner | Why |
|-------|-------|-----|
| Scroll/scrub progress per section | GSAP ScrollTrigger → mutable refs / zustand transient | 60fps updates must never trigger React renders. R3F `useFrame` reads refs directly. |
| `loaderDone`, `soundOn`, `adventureMode` (Konami), `devMode` | `zustand` global store | Cross-cutting, low-frequency. |
| Ring configuration (material, halo, size, storage, accessories, model) | `zustand` (single source for Studio, Preorder, 3D scenes) | Studio and Preorder share it; 3D materials subscribe without prop drilling. |
| Derived price | Selector over config store | Pure function of config — never stored. |
| Local UI (active feature tab, open dialog, hovered card) | Component `useState` | No reason to globalize. |
| Reduced-motion preference | `useReducedMotion` hook + GSAP `matchMedia` | Read once, gates every animation system. |

No server state, no fetching layer — the product is fictional; all data lives in
typed constants under `src/lib/data/`.

---

## 5. Animation Architecture

Three engines, each with a strict jurisdiction (so they never fight):

1. **GSAP + ScrollTrigger** — everything bound to scroll: pinned scenes
   (Reveal, Story, Exploded, Roadmap), scrubbed progress, SplitText headline
   reveals, counters. Lenis drives `ScrollTrigger.update` via `gsap.ticker`
   (`lagSmoothing(0)`), the canonical integration.
2. **Framer Motion** — everything bound to *state and pointer*: magnetic
   buttons, hover/tap micro-interactions, layout transitions, dialog
   enter/exit, testimonial parallax springs, `AnimatePresence` for the loader.
3. **R3F `useFrame`** — everything inside WebGL: ring rotation/assembly,
   material lerps, neural pulses, float idle motion. Reads scroll progress
   from refs written by ScrollTrigger; never re-renders React.

**Motion language** (see DESIGN-SYSTEM.md for tokens): cinematic ease
(`power3.out` / `[0.16, 1, 0.3, 1]`), 0.6–1.2s durations for hero moves,
60–90ms stagger, no generic fade-ins — elements *arrive* (translate + blur +
clip) or *assemble* (3D). Idle motion is sub-pixel and slow (breathing, not
bouncing).

**Reduced motion**: one global gate. Lenis disabled, ScrollTriggers jump to
final state (`gsap.matchMedia`), Framer `MotionConfig reducedMotion="user"`,
R3F scenes render static hero frames, videos show posters. The story remains
fully readable as a document.

---

## 6. Performance Strategy

Budget: Lighthouse ≥95, 60fps scroll, first paint < 1.5s on fast 4G.

- **Code splitting**: every heavy section (`ProductReveal`, `Showcase3D`,
  `ExplodedView`, `NeuralBrain`, `Studio`) is `next/dynamic`-imported from a
  client shell — three.js never enters the initial bundle.
- **LazyScene**: WebGL canvases mount via IntersectionObserver (`rootMargin:
  600px`) and unmount when far off-screen — at most ~2 GL contexts alive.
- **No external 3D/HDRI assets**: the ring is procedural geometry; environment
  lighting comes from drei `<Environment>` rendering in-scene Lightformers to
  a cubemap (zero network, tiny memory).
- **DPR clamp** `[1, 1.75]`, `powerPreference: "high-performance"`, no
  postprocessing chain (glow via additive sprites/emissive instead of bloom).
- **GPU-only animation** outside WebGL: `transform`/`opacity`/`filter`,
  `will-change` applied only by GSAP during tweens.
- **Procedural "video"**: hero/section films are canvas-generated gradients +
  grain (a deliberate placeholder system) — zero video bytes until real
  footage exists; the `CinematicVideo` API (poster, lazy, quality) is already
  shaped for a real `<video>` swap.
- **Fonts**: Geist Sans/Mono via the `geist` package — local files through
  `next/font/local`, zero layout shift, no Google Fonts request.
- **Re-render hygiene**: scroll values live in refs/transient zustand; R3F
  materials are memoized and mutated, not recreated; data arrays are module
  constants.
- **Static output**: the entire page is statically prerendered at build time.

---

## 7. SEO Strategy

- **Metadata API** (`app/layout.tsx`): title template, description, keywords,
  canonical via `metadataBase`, theme color, robots directives.
- **Open Graph + Twitter cards**: generated `opengraph-image` (1200×630) via
  `ImageResponse` — always in sync with the brand, zero design drift.
- **Structured data (JSON-LD)**: `Organization`, `Product` (with `Offer`s for
  both models, aggregate rating), `FAQPage` (preorder FAQ) — rendered in a
  `<script type="application/ld+json">` from typed builders in `lib/seo.ts`.
- **`app/sitemap.ts` + `app/robots.ts`** generated routes.
- **Semantic HTML**: one `<h1>`, sectioned `<h2>`/`<h3>` hierarchy, `<main>`,
  landmark roles — the cinematic page is still a legible document.
- Static prerender ⇒ full HTML for crawlers, no JS required for content.

---

## 8. Accessibility Strategy (WCAG 2.1 AA)

- **Keyboard**: skip-to-content link, logical tab order, all interactive
  elements native (`button`, `a`, `input`, Radix Dialog for the gallery
  lightbox — focus trap, `Esc`, focus restore for free).
- **Focus states**: a global `:focus-visible` ring token (2px accent outline +
  offset) — never removed, styled to match the brand.
- **ARIA**: decorative canvases/particles `aria-hidden`; meaningful 3D scenes
  get `role="img"` + descriptive labels; loader announces progress via
  `role="status"` + `aria-live="polite"`; configurators are labelled
  radio/checkbox groups (real inputs, styled).
- **Reduced motion**: first-class (see §5) — the page is fully consumable
  without motion.
- **Contrast**: body text ≥ 7:1 (near-white on near-black), secondary text
  ≥ 4.6:1; accent-on-dark checked per token in DESIGN-SYSTEM.md.
- **Content honesty**: all stats/testimonials are part of fictional marketing
  copy; forms label themselves clearly ("concept — no payment taken").

---

## 9. Design Tokens

Authoritative list with rationale in [`DESIGN-SYSTEM.md`](./DESIGN-SYSTEM.md).
Summary: tokens are CSS custom properties declared in Tailwind v4 `@theme`,
consumed as utilities (`bg-surface`, `text-accent`, `font-display`, …) and by
JS via `lib/tokens.ts` (single source for three.js colors).

- **Color**: `void` #04050a → `surface` #0a0c14 → `elevated` #11141f layered
  darks; `ink` #f4f6fb / `ink-dim` #9aa3b5 text; `accent` #38e1ff (Derek
  cyan), `aurora` #8b7bff (violet), `ember` #ffb454 (warm amber), `pulse`
  #ff5d8f (health pink); material swatches for titanium/carbon/ceramic/midnight.
- **Type scale**: `display-2xl` clamp(4rem→9rem) … `body-sm`, tracking −0.04em
  on display sizes, Geist Sans (display+body), Geist Mono (specs/HUD).
- **Spacing**: 4px base, section rhythm `--space-section` clamp(7rem→12rem).
- **Radii**: 12 / 20 / 28 / full — soft, hardware-like.
- **Motion**: `--ease-cinematic` cubic-bezier(0.16,1,0.3,1), durations 200/400/
  700/1200ms, stagger 70ms.
- **Materials (3D)**: physical material params per finish, mirrored as UI swatches.

---

## 10. Folder Structure

```
/home/user/Derek
├── docs/
│   ├── ARCHITECTURE.md            ← this file
│   └── DESIGN-SYSTEM.md
├── public/                        (favicon.svg, og fallback)
├── src/
│   ├── app/
│   │   ├── layout.tsx             metadata, fonts, providers, JSON-LD
│   │   ├── page.tsx               section composition (server shell)
│   │   ├── globals.css            Tailwind v4 @theme tokens + base styles
│   │   ├── opengraph-image.tsx    generated OG card
│   │   ├── sitemap.ts / robots.ts / manifest.ts
│   ├── components/
│   │   ├── providers/             smooth-scroll, sound, easter-eggs
│   │   ├── loader/                cinematic-loader
│   │   ├── nav/                   navbar
│   │   ├── sections/              hero, product-reveal, showcase-3d, story,
│   │   │                          features, exploded-view, neural-brain,
│   │   │                          comparison, studio, performance-stats,
│   │   │                          gallery, testimonials, roadmap, preorder,
│   │   │                          footer  (+ client lazy shells)
│   │   ├── three/                 lazy-scene, derek-ring, ring-materials,
│   │   │                          stage-environment, neural-network
│   │   └── ui/                    button, badge, dialog, glass-card,
│   │                              section-heading, magnetic, text-reveal,
│   │                              animated-counter, cinematic-video,
│   │                              custom-cursor, grain, scroll-hint
│   ├── hooks/                     use-reduced-motion, use-in-view,
│   │                              use-pointer-parallax
│   └── lib/
│       ├── gsap.ts                plugin registration (ScrollTrigger, SplitText)
│       ├── store.ts               zustand: app + ring config + pricing selectors
│       ├── tokens.ts              JS mirror of design tokens
│       ├── seo.ts                 JSON-LD builders
│       ├── utils.ts               cn()
│       └── data/                  features, chapters, comparison, roadmap,
│                                  testimonials, gallery, pricing, specs
├── next.config.ts · tsconfig.json · postcss.config.mjs · package.json
└── components.json                (shadcn-style conventions)
```

**Build order**: tokens/config → primitives → providers/loader → sections in
narrative order → SEO surfaces → performance pass → build verification.
