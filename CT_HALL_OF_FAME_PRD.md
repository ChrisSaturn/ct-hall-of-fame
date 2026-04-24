# CT HALL OF FAME - PRD + System Architecture

## Document Info

- Date: 2026-04-24
- Status: Draft v0.1
- Scope: MVP

## 1) Product Definition

CT HALL OF FAME is a global, playful, Solana-first platform where users:

- Submit Crypto Twitter (CT) tweet URLs.
- Vote one tweet at a time in swipe style:
  - Right swipe = upvote
  - Left swipe = downvote
- View all-time ranked tweets by score.
- Optionally mint submitted tweets into Solana compressed NFTs (cNFTs).

Core loop priority for MVP:

- Ranking/voting first.
- cNFT minting optional.

## 2) Product Goals And Non-Goals

### Goals (MVP)

- On-chain tweet submission and voting.
- Simple, transparent ranking score.
- Duplicate prevention for tweet submissions.
- Optional Bubblegum cNFT mint flow.
- Basic moderation with report/takedown.

### Non-Goals (MVP)

- User profiles and social graph.
- Rank filters (time, category, etc.).
- Vote weight multipliers or advanced reputation.
- Vote undo flow.
- Dedicated backend service or off-chain database as source of truth.

## 3) Users And Roles

- Player:
  - Must log in to use the app.
  - Can submit tweet URL, vote, optionally mint cNFT, and report content.
- Moderator (single initial role):
  - Can review reports.
  - Can hide/flag/remove invalid content from active ranking.

## 4) User Experience Requirements

- Login required for all interactions (browse + vote + submit + mint).
- Target auth direction: Privy with X login plus wallet support.
- Feed is one tweet at a time.
- Daily hard vote limit: 100 votes per wallet.
- One vote per wallet per tweet.
- Equal vote weight for all users.
- Leaderboard displays absolute rank number only.
- Ranking scope is all-time only.

## 5) Tweet Submission Rules

- Source: user-submitted tweet URL.
- Allowed: original tweets, replies, quote tweets.
- Not allowed: retweets.
- No tweet age limit.
- Duplicate submissions blocked by canonical tweet ID.
- If tweet becomes deleted/private, mark as invalid and remove from active voting feed.

## 6) cNFT Rules

- Standard: Solana Bubblegum compressed NFTs.
- Rollout: devnet first, then mainnet.
- Mint cost paid by user.
- Anyone can mint any valid tweet entry.
- Duplicate mint target by tweet ID is blocked at submission layer.
- cNFTs are transferable/tradable.
- Creator royalties enabled in MVP.
- Metadata payload includes:
  - Canonical tweet URL
  - Canonical tweet ID
  - Tweet screenshot/image URI
  - Submitter wallet
  - Timestamps
  - Optional score snapshot at mint time

## 7) System Architecture (MVP)

### 7.1 Components

- Frontend: Next.js app in `nextjs-boilerplate/`.
- Server: Next.js API Routes (no dedicated backend service).
- On-chain source of truth:
  - Tweet registry
  - Voting state
  - Vote quota
  - Moderation/report state
- NFT layer: Bubblegum cNFT minting.
- Infra:
  - Solana RPC provider
  - Cloudflare WAF/rate-limit/challenge for anti-bot perimeter

### 7.2 On-Chain Data Model

- `TweetEntry` PDA (keyed by canonical `tweet_id_hash`)
  - `tweet_url`
  - `tweet_id`
  - `submitter`
  - `upvotes`
  - `downvotes`
  - `score`
  - `status` (`active`, `reported`, `hidden`, `invalid_deleted_or_private`)
  - `cnft_reference` (or collection pointer)
  - `created_at`, `updated_at`
- `VoteRecord` PDA (keyed by `tweet_id_hash + voter_wallet`)
  - `direction` (`up` or `down`)
  - `created_at`
- `DailyVoteQuota` PDA (keyed by `voter_wallet + utc_day_index`)
  - `votes_used`
- `ReportRecord` PDA (keyed by `tweet_id_hash + reporter_wallet`)
  - `reason_code`
  - `created_at`
- `ModeratorConfig` account
  - `moderator_wallet`
  - `permissions`

### 7.3 Core Program Instructions

- `submit_tweet(...)`
- `vote(...)`
- `report_tweet(...)`
- `moderate_tweet(...)` (moderator-only)
- `mint_tweet_cnft(...)`

### 7.4 Read Path Without Database

- API routes query on-chain state directly through RPC.
- Leaderboard derives `score = upvotes - downvotes`.
- For MVP scale, direct account scans are acceptable.
- If scale grows, add optional caching/indexing while keeping on-chain as source of truth.

## 8) App Surface (MVP)

- `/` Landing + login/connect.
- `/rank` Swipe voting screen.
- `/leaderboard` Ranked tweet list.
- `/submit` Tweet URL submission + optional mint action.
- `/tweet/[id]` Tweet detail page.
- `/moderation` Moderator queue/actions.
- `/legal/terms`
- `/legal/privacy`

## 9) API Route Sketch (Next.js)

- `POST /api/submit`
- `POST /api/vote`
- `POST /api/report`
- `POST /api/mint`
- `GET /api/feed`
- `GET /api/leaderboard`
- `GET /api/tweet/:id`
- `POST /api/moderate`

Each write route should:

- Verify session and wallet signature.
- Apply anti-abuse checks.
- Submit transaction to Solana program.

## 10) Security And Abuse Baseline

- Wallet-bound actions with signed intent.
- Cloudflare anti-bot protection at edge.
- One-wallet-one-vote-per-tweet enforcement on-chain.
- Hard daily vote cap on-chain.
- URL canonicalization before writing state.
- Moderator emergency hide/remove path.

## 11) Moderation, Legal, Trust

- Report and takedown flow included in MVP.
- Terms and Privacy pages included in MVP.
- Store URL + metadata + image reference rather than full tweet corpus.
- Moderator can mark content invalid/hidden on policy violation or deleted/private status.

## 12) Open Decisions

- Final auth implementation:
  - Privy only
  - Hybrid with standard Solana wallet adapters
- Retweet detection strategy without X API credentials.
- Screenshot pipeline:
  - User-provided image
  - Automated capture + permanent storage
- Whether mint eligibility should require minimum score.
- Whether moderation actions are fully on-chain or mixed off-chain policy + on-chain status.
