# Divine Taiwo — Portfolio

A single-page portfolio built with Next.js 14 (App Router), TypeScript, and Tailwind CSS.

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Deploy to Vercel

**Option A — via GitHub (recommended)**
1. Push this folder to a new GitHub repo:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. Go to [vercel.com/new](https://vercel.com/new), import the repo, and click **Deploy**.
   Vercel auto-detects Next.js — no config needed.

**Option B — via Vercel CLI**
```bash
npm i -g vercel
vercel
```
Follow the prompts, then `vercel --prod` to ship to production.

## Editing content

All copy lives in `app/page.tsx` in three arrays at the top of the file:
- `CAPABILITIES` — the skills matrix
- `SYSTEMS` — the three projects (Dressdown, Mira, VoteWise)

Contact details (email/phone) are passed as props to `<CopyEmail />` and in the
`tel:` link in the Contact section. The hero headline text is in
`components/Hero.tsx` (`HEADLINE_WORDS`).

**Before you publish:** a few metrics pulled from your resume — the 60%/40%/80%
figures in the Dressdown, Mira, and VoteWise sections — read as testing/estimate
numbers rather than measured production data. Double-check they're numbers you're
comfortable standing behind publicly before this goes live; swap or soften any
that were placeholders.

## What's new: interactive/motion layer

- **Preloader** (`components/Preloader.tsx`) — a short boot sequence on first
  paint. Skipped entirely under `prefers-reduced-motion`.
- **Kinetic hero text + entrance choreography** (`components/Hero.tsx`) — the
  headline reveals word-by-word via GSAP, timed to finish right as the
  preloader exits (see `lib/motion.ts` for the shared timing constants).
- **Interactive 3D globe** (`components/Globe.tsx`) — a real Three.js/
  react-three-fiber wireframe globe (not an SVG illusion), auto-rotating with
  a marker on Abuja and drag-to-rotate via OrbitControls. It's dynamically
  imported with `ssr: false` and code-split into its own chunk, so it doesn't
  add to the initial page weight — `components/GlobeFallback.tsx` (the old
  flat SVG) shows while that chunk loads.
- **Scroll-triggered reveals** (`components/ScrollReveals.tsx`) — GSAP
  ScrollTrigger staggers in the Capabilities grid, Systems panels, and Log
  cards as you scroll. Add the `reveal` or `reveal-stagger` class to any
  element/container to opt it into this.
- **Custom cursor** (`components/CustomCursor.tsx`) — a dot + ring that
  follows the pointer and expands on hover over links/buttons. Desktop
  (fine-pointer) only; falls back to the system cursor on touch devices,
  under reduced motion, and if JS doesn't run.
- **No-JS / reduced-motion safety net** — entrance/scroll animations hide
  content via CSS by default so there's no flash-of-content before JS runs.
  `app/layout.tsx` flips a `no-js` → `js` class on `<html>` synchronously, and
  `globals.css` forces everything back to visible for `.no-js` and
  `prefers-reduced-motion: reduce`, so nothing is ever permanently hidden.

## Stack

- Next.js 14 (App Router) + TypeScript
- Tailwind CSS
- Three.js + @react-three/fiber + @react-three/drei (hero globe, lazy-loaded)
- GSAP + ScrollTrigger (entrance and scroll choreography)
- next/font (Space Grotesk, IBM Plex Mono, IBM Plex Sans — self-hosted at build time, no runtime request to Google)
