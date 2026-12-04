# Career OS

A student-focused AI career companion for exploring interests, reviewing a chosen career goal, and planning practical next steps across a ten-year horizon.

**Live website (cinematic):** [career-os-cinematic.netlify.app](https://career-os-cinematic.netlify.app)  
**Original app:** [career-os-am6czugx.manus.space](https://career-os-am6czugx.manus.space)

## Features

An interactive Three.js career universe and searchable career library help students explore possibilities. A guided session asks exactly ten reflective questions and captures the student's stage, region, and chosen goal.

A server-side AI coach answers questions with optional web research. The goal review explains supporting reasons, trade-offs, and a small experiment to test the direction. A four-phase ten-year roadmap connects the goal to skills, experiences, and immediate actions. Plans can be downloaded as Markdown.

Profiles and reports are saved in the current browser, not an account database. Local-data clearing and outdated-report warnings are included. AI guidance is not a validated aptitude test or a prediction of future outcomes. Important admissions, licensing, cost, and career requirements should be checked with official local sources.

## Cinematic site (`site/`)

A static, no-build version of Career OS with three real-time three.js scenes:

- **The well**: fall down a shaft of 144 career screens that play faster as you scroll, then land in a rotunda where a featured career is pulled off the wall with a glow matched to its image.
- **The route**: Moon dust clears, Earth rises, and a trajectory draws itself to 384,400 km with roadmap milestones.
- **The shelf**: the ten-question result is counted down from fifth to first as disc cases on a turning platter; opening one rolls the disc out and dives into the roadmap.

Career images in `site/img/` were generated with SD-Turbo (stabilityai/sd-turbo). three.js, GSAP and Lenis load from public CDNs.

Run locally with any static server, for example `npx serve site`. It deploys to GitHub Pages through `.github/workflows/pages.yml` on every push to `main` that touches `site/` (enable Pages with source "GitHub Actions" in the repository settings).

Outside claude.ai the AI ranking falls back to the built-in local scoring model, so the site always works without keys.

## Technology

React 19, TypeScript, Vite, Tailwind CSS, Wouter, and Three.js power the frontend. The backend uses Node.js, Express, tRPC, and Zod. AI credentials remain server-side. The current application does not require a database; optional starter database helpers remain in the repository.

## Development

Use Node.js 22 and pnpm 10.18.0.

```bash
corepack enable
corepack prepare pnpm@10.18.0 --activate
pnpm install --frozen-lockfile
pnpm dev
```

The development server uses port 3000 unless `PORT` is supplied.

```bash
pnpm check       # TypeScript checks
pnpm test        # Mocked automated tests
pnpm build       # Build the client and server
pnpm start       # Serve the production build
```

The application passed its production build and 17 mocked automated tests before this repository transfer. One small live AI integration request also exercised the research-enabled service; repeated tests use mocks.

## Hosting

The live full-stack application is hosted on Manus at the link above. The root `Dockerfile` builds and runs the Node.js server, and `/api/health` is its readiness endpoint.

GitHub Pages alone cannot run this application's Node.js AI backend. Independent deployment requires a Node.js/container host and compatible AI service access. The current server reads `MANUS_API_URL` and `MANUS_API_KEY` at runtime. Supply secrets through the hosting environment; never put them in source control or browser code. An unrelated AI provider may require an adapter because model IDs and web-search request formats differ.

This repository contains the full tracked application source and original Git history copied into the owner's existing `SR12a-crypto/CareerOS` repository. The existing Manus deployment's managed repository connection is separate: copying the source here does not rebind that connection or enable automatic deployments from this repository. Provider credentials, browser-local student data, dependency folders, and generated build artifacts are not included.
