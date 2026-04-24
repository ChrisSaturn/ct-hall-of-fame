# Changelog

## 2026-04-24

- Scaffolded a new Next.js boilerplate with `create-next-app@latest`.
- Created app in `nextjs-boilerplate/` because the workspace folder name includes spaces and cannot be used as an npm package name.
- Installed latest scaffolded baseline:
  - `next@16.2.4`
  - `react@19.2.4`
  - `react-dom@19.2.4`
  - `typescript@^5`
  - `tailwindcss@^4`
  - `eslint@^9`
- Added documentation chain files:
  - `PROJECT_ARCHITECTURE.md`
  - Updated `nextjs-boilerplate/README.md`
- Added `CT_HALL_OF_FAME_PRD.md` with concise MVP PRD + system architecture for:
  - Global CT tweet ranking (swipe upvote/downvote)
  - Optional Solana Bubblegum cNFT minting
  - On-chain-only source of truth with Next.js API routes
  - Moderation/report-takedown baseline and legal page requirements
- Updated `PROJECT_ARCHITECTURE.md` to include the product documentation chain and MVP direction snapshot.
