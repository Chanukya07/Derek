# DEREK — Design System

The Derek design language: **"midnight playground."** Premium, cinematic and
spatial like a keynote film — but warm, rounded and luminous, because the
product lives on a child's hand. Every decision below is a token; every token
exists in exactly one place (`globals.css` `@theme`, mirrored for WebGL in
`lib/tokens.ts`).

---

## 1. Color System

Dark-first. The page is a stage: light belongs to the product and the data,
not the chrome.

### Surfaces (the stage)

| Token | Value | Use |
|---|---|---|
| `void` | `#04050a` | Page background, deepest layer |
| `surface` | `#0a0c14` | Section panels |
| `elevated` | `#11141f` | Cards, nav glass base |
| `line` | `rgba(244,246,251,0.08)` | Hairline borders |
| `line-strong` | `rgba(244,246,251,0.16)` | Emphasized borders |

### Ink (text)

| Token | Value | Contrast on `void` | Use |
|---|---|---|---|
| `ink` | `#f4f6fb` | 17.8:1 | Headlines, primary copy |
| `ink-dim` | `#9aa3b5` | 7.4:1 | Secondary copy |
| `ink-faint` | `#5d6577` | 4.6:1 | Captions, HUD labels (≥AA large) |

### Light (the product's voice)

| Token | Value | Meaning |
|---|---|---|
| `accent` | `#38e1ff` | Derek cyan — the halo, presence, interactivity |
| `aurora` | `#8b7bff` | Intelligence, memory, depth gradients |
| `ember` | `#ffb454` | Warmth, family, rewards |
| `pulse` | `#ff5d8f` | Health, heartbeat, SOS urgency |
| `mint` | `#5ef0b0` | Success, safe zones |

Gradients are always 2–3 of these lights over `void`, blurred 80–140px,
≤ 35% opacity — color is *atmosphere*, never fill.

### Material swatches (mirrors of 3D finishes)

| Finish | UI swatch | 3D physical params |
|---|---|---|
| Titanium | `#c9ced8` | metalness 1.0 · roughness 0.30 |
| Carbon Fiber | `#16181f` | metalness 0.6 · roughness 0.42 |
| Ceramic White | `#f3f5f7` | metalness 0.05 · roughness 0.18 · clearcoat 1 |
| Midnight | `#0b0c10` | metalness 0.4 · roughness 0.85 |

---

## 2. Typography Scale

**Geist Sans** for display and body (engineered, warm, zero-network via
`next/font/local`); **Geist Mono** for specs, HUD chrome and numbers — the
"engineering subtitle" voice.

Fluid scale (clamp between 390px and 1600px viewports):

| Token | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| `display-2xl` | clamp(4rem, 10vw, 9.5rem) | 600 | −0.045em | Hero "MEET DEREK" |
| `display-xl` | clamp(3rem, 7vw, 6.5rem) | 600 | −0.04em | Chapter titles |
| `display-lg` | clamp(2.25rem, 5vw, 4.25rem) | 600 | −0.03em | Section headings |
| `heading` | clamp(1.5rem, 2.5vw, 2.25rem) | 560 | −0.02em | Card titles |
| `body-lg` | 1.125–1.25rem | 400 | −0.01em | Lede paragraphs |
| `body` | 1rem | 400 | 0 | Default |
| `caption` | 0.8125rem | 500 | +0.02em | Meta |
| `hud` | 0.75rem mono | 500 | +0.14em uppercase | Section indices, spec labels |

Rules: display lines ≤ 12 words; line-height 0.95–1.05 on display, 1.6 on
body; numbers always mono with `font-variant-numeric: tabular-nums`.

---

## 3. Spacing System

4px base unit (Tailwind default scale) plus rhythm tokens:

| Token | Value | Use |
|---|---|---|
| `--space-section` | clamp(7rem, 14vh, 12rem) | Vertical gap between acts |
| `--space-gutter` | clamp(1.25rem, 4vw, 4rem) | Page gutters |
| `--container` | 80rem max | Reading measure for sections |
| `--container-wide` | 96rem max | Full-bleed-ish frames |

Pinned scenes own their own height (200–400vh) — rhythm tokens apply between
unpinned sections only.

---

## 4. Radius, Depth & Glass

| Token | Value |
|---|---|
| `radius-sm / md / lg / xl` | 12 / 20 / 28 / 9999px |
| Glass recipe | `bg-white/[0.04]` + `backdrop-blur-2xl` + 1px `line` border + inner top highlight `inset 0 1px 0 rgba(255,255,255,0.06)` |
| Depth | No drop shadows on dark; depth = blur layering + glow (`0 0 80px -20px accent/40`) + scale parallax |

---

## 5. Motion System

| Token | Value | Use |
|---|---|---|
| `--ease-cinematic` | `cubic-bezier(0.16, 1, 0.3, 1)` | Default for arrivals |
| `--ease-snap` | `cubic-bezier(0.65, 0, 0.35, 1)` | Mechanical/assembly |
| `dur-fast / base / slow / epic` | 200 / 400 / 700 / 1200ms | Micro → hero |
| Stagger | 70ms (text chars 14ms) | Group reveals |
| Springs (Framer) | `stiffness 260, damping 28` UI · `stiffness 120, damping 18` magnetic | Pointer physics |

Choreography rules:

1. Nothing merely fades — elements **arrive** (y + blur + clip) or **assemble** (3D).
2. Scroll-scrubbed scenes use linear mapping + `scrub: 0.8` smoothing; eases
   belong to time-based tweens only.
3. Idle motion ≤ 6px amplitude, ≥ 4s period (breathing, never bouncing).
4. One hero motion per viewport; supporting elements stagger off it.
5. `prefers-reduced-motion`: every system collapses to opacity ≤ 200ms or
   static final states.

---

## 6. Component System

shadcn/ui conventions (cva variants, `cn()` merge, Radix primitives where
behavior is non-trivial — Dialog for the lightbox):

- **Button**: `primary` (accent glow), `ghost` (glass), `outline` (hairline);
  sizes `sm/md/lg/xl`; always wrapped in `Magnetic` on pointer-fine devices.
- **GlassCard**: the universal panel (glass recipe above), optional `glow` edge.
- **SectionHeading**: HUD index (`01 / AWARENESS`) + display title + lede —
  enforces the typographic hierarchy everywhere.
- **AnimatedCounter**: mono digits, GSAP snap, fires on enter.
- **CinematicVideo**: procedural canvas film (poster → lazy animate in view),
  the placeholder contract for future real footage.
- **TextReveal**: SplitText chars/lines with blur-arrival; falls back to
  static text under reduced motion.

---

## 7. Theme Architecture

Tailwind v4 CSS-first: all tokens are `@theme` custom properties →
auto-generated utilities. Dark is the only theme (the product film is shot at
night), but every color reads from a variable, so a light theme is a token
swap, not a refactor. JS consumers (three.js materials, canvas gradients)
import from `lib/tokens.ts` — no hex literals inside components.
