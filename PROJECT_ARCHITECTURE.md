# Project Architecture

## Overview

This workspace contains a freshly scaffolded Next.js boilerplate in:

- `nextjs-boilerplate/`

The project was created with `create-next-app@latest` on `2026-04-24`.

## Why The App Is In A Subfolder

The parent workspace folder name contains spaces (`ct hall of fame`), which is not a valid npm package name.  
To keep dependencies and scripts valid, the app is scaffolded in the valid package directory `nextjs-boilerplate/`.

## Stack Baseline

- `next`: `16.2.4`
- `react`: `19.2.4`
- `react-dom`: `19.2.4`
- `typescript`: `^5`
- `tailwindcss`: `^4`
- `eslint`: `^9`

## Product Documentation Chain

- `CT_HALL_OF_FAME_PRD.md` (MVP product requirements + system architecture)
- `PROJECT_ARCHITECTURE.md` (workspace and technical baseline)
- `CHANGELOG.md` (dated change history)

## Product Direction Snapshot (MVP)

- Product: CT HALL OF FAME (global, playful consumer app).
- Core loop: submit tweet URL, swipe upvote/downvote, view all-time rank.
- Chain: Solana-first, with Bubblegum cNFT minting as optional flow.
- Backend model: Next.js API routes + on-chain source of truth (no dedicated backend DB).

## Directory Layout

```text
ct hall of fame/
├── CT_HALL_OF_FAME_PRD.md
├── CHANGELOG.md
├── PROJECT_ARCHITECTURE.md
└── nextjs-boilerplate/
    ├── src/
    ├── public/
    ├── package.json
    └── README.md
```

## Runbook

From `nextjs-boilerplate/`:

- `npm run dev` starts local development server.
- `npm run build` builds production bundle.
- `npm run start` runs production server.
- `npm run lint` runs ESLint checks.
