# Career OS

A student-focused AI career companion for exploring interests, reviewing a chosen career goal, and planning practical next steps across a ten-year horizon.

**Live website:** [career-os-am6czugx.manus.space](https://career-os-am6czugx.manus.space)

## Features

An interactive Three.js career universe and searchable career library help students explore possibilities. A guided session asks exactly ten reflective questions and captures the student's stage, region, and chosen goal.

A server-side AI coach answers questions with optional web research. The goal review explains supporting reasons, trade-offs, and a small experiment to test the direction. A four-phase ten-year roadmap connects the goal to skills, experiences, and immediate actions. Plans can be downloaded as Markdown.

Profiles and reports are saved in the current browser, not an account database. Local-data clearing and outdated-report warnings are included. AI guidance is not a validated aptitude test or a prediction of future outcomes. Important admissions, licensing, cost, and career requirements should be checked with official local sources.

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
