# Derek — Improvement Roadmap

Prioritized, concrete next steps. Each tier is shippable on its own; tiers are
ordered by impact-per-effort, with Tier 1 deliberately being "make it public,"
because a URL beats a repo for portfolios and recruiters.

---

## Tier 1 — Ship it (a weekend, zero cost)

1. **Deploy to Vercel.** The build is fully static — zero config:
   `vercel` CLI or "Import Project" on vercel.com → framework auto-detected →
   done. Then set the real domain in `src/lib/seo.ts` (`SITE.url`) so
   canonical/OG/sitemap URLs are correct.
2. **GitHub repo hygiene.** Description ("Cinematic product site for a kids'
   smart ring — Next.js 15, R3F, GSAP"), topics (`nextjs`, `threejs`,
   `react-three-fiber`, `gsap`, `tailwindcss`, `portfolio`), social preview
   image (use `/opengraph-image`), pin the repo on your profile.
3. **Add a LICENSE** (MIT) and a screenshot/GIF at the top of the README —
   repos with visuals get dramatically more engagement.
4. **Lighthouse pass on the deployed URL** and record the scores in the
   README (run on production, not dev).

## Tier 2 — Product & visual depth

1. **Real 3D asset.** Replace the procedural ring with a sculpted GLB
   (Blender): beveled shell, screen-accurate sensor pods, baked AO.
   Compress with Draco + KTX2 textures; keep the procedural ring as the
   low-end/`prefers-reduced-data` fallback.
2. **Selective bloom** via `@react-three/postprocessing` on the halo only,
   gated behind a GPU-tier check (`detect-gpu`) so low-end devices skip it.
3. **Real film footage** in the `CinematicVideo` slots — the component
   already has the `<video>` contract (poster, lazy, in-view playback), so
   real footage is a drop-in swap.
4. **Sound design.** Synthesized UI ticks on section transitions and halo
   ignition (WebAudio, behind the existing sound toggle + reduced-motion gate).
5. **Shareable configurations.** Serialize the studio config into the URL
   (`?finish=ceramic&halo=mint&size=M`) so kids can send parents their build —
   also a great systems-design talking point.

## Tier 3 — Engineering rigor (interview gold)

1. **E2E tests in CI.** The Playwright verification used during development
   (full-journey scroll, console-error budget = 0, reserve flow, Konami)
   formalized into `tests/e2e/` + GitHub Actions on every PR.
2. **Unit tests** (Vitest) for `computePrice`, store transitions, and token
   integrity (e.g., every finish has a swatch + material params).
3. **Lighthouse CI** with budgets (`performance ≥ 95`, `a11y = 100`) and
   bundle-size gates — fail the build on regression.
4. **WebGL resilience.** Error boundary around each `LazyScene` with a static
   poster fallback; feature-detect WebGL and degrade to the reduced-motion
   experience instead of a blank canvas.
5. **Real reservation backend.** Server Action + Postgres (Supabase/Neon),
   email confirmation (Resend), rate limiting — upgrades the concept into a
   full-stack case study.
6. **i18n** with `next-intl`. The product translates 120 languages; the site
   translating itself (even just EN/HI/ES) is the perfect brand flex.
7. **Web Vitals telemetry** (Vercel Analytics or a tiny `/vitals` endpoint)
   to back the performance story with field data.
8. **Axe audit + manual keyboard walkthrough** of the configurator and
   gallery dialog; document findings/fixes in `docs/`.

## Tier 4 — Wow (when bored)

- **WebGPU renderer** behind a flag (`three/webgpu`) with a perf comparison.
- **WebXR try-on** — hand tracking to "wear" the ring on camera.
- **Scroll-linked audio mix** — the ambient drone evolves per act.
- **Konami leaderboard** — persist adventure-mode discoveries.

---

## Using this project to get hired

- **Resume bullet (frontend roles):** "Built and shipped a cinematic 3D
  product site (Next.js 15, React 19, Three.js/R3F, GSAP, Tailwind v4):
  scroll-driven 3D assembly, real-time configurator, fully static build at
  241 kB first-load JS, zero-console-error E2E verification, WCAG-AA
  reduced-motion support."
- **Resume bullet (AI roles):** pair it with your RAG/MCP work — "Designed
  the product narrative and on-device-AI story for a concept AI wearable,
  including a real-time neural-network visualization in WebGL."
- **90-second interview demo script:** loader (procedural, zero assets) →
  scroll assembly ("scroll writes to refs, R3F reads them — no React
  re-renders at 60fps") → studio ("one Zustand store drives 3D, pricing and
  checkout") → reduced-motion toggle ("the whole story still reads as a
  document") → Konami finale.
- **Be ready for:** "why no real videos?" (placeholder contract, shown in
  code), "how would you test this?" (E2E suite above), "what would you cut
  for mobile?" (GPU-tier gating, DPR clamp — already in).
