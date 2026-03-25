# BagPipes Studio

**AI-powered music creation platform on Solana.**

Create songs with AI, publish to a community feed, launch Solana tokens for your tracks, and earn revenue via token gated asset downloads.

**Live:** [bagpipes.studio](https://bagpipes.studio)

---

## What It Does

- **AI Music Generation** — Describe a vibe, pick a genre, and the AI generates full tracks with lyrics, vocals, and instrumentals powered by Google Gemini, Minimax, and Archy v1
- **Artist Profiles** — Create artist identities, manage a discography, organize tracks into albums/EPs/playlists
- **Community Explore** — Browse and play published tracks from all creators with likes, play counts, and sharing
- **Token Launches** — Launch a Solana SPL token for any track via [bags.fm](https://bags.fm) integration
- **Token-Gated Downloads** — Community downloads require holding the song's token (400K+) or the $BAGPIPES platform token (10M+). Creator downloads are always free
- **Wallet Auth** — Sign in with your Solana wallet (Phantom, Solflare, Backpack, etc.) — no emails, no passwords
- **Credit System** — Start with 10,000 credits. Buy more with crypto via NOWPayments

---

## Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React 19, TypeScript, Vite 6, Tailwind CSS v4 |
| Backend | Real-time database, serverless functions, file storage |
| AI | Google Gemini (`@google/genai`) — lyrics, titles, text-to-speech audio |
| AI | Custom Model "Archy v1" text to music engine |
| Wallet | `@solana/wallet-adapter-react`, `@solana/web3.js` |
| Animation | Framer Motion |
| Icons | Lucide React |
| Payments | NOWPayments (crypto checkout) |

---

## How It Works

### Authentication
```
Solana Wallet -> Sign Message -> Backend (verify signature) -> Session Token -> localStorage
```
No JWT, no OIDC. Session-based auth with wallet signature verification on first connect and automatic session resumption on return visits.

### Music Generation
```
User Input (genre, mood, lyrics)
  -> AI (text generation)
    -> Review Modal (user approves)
      -> Archy V1 (audio generation)
        -> Upload to DB and Cloudflare
          -> Save Track Metadata
```
Two-phase generation: AI generates text content first for user review, then produces audio after approval. Each generation costs 600 credits.

### Token Gating
Downloads on community pages (Explore, Track) are gated behind Solana SPL token ownership:

| Condition | Access |
|-----------|--------|
| Track creator | Always free |
| Hold 400K+ of the song's token | Unlocks that song |
| Hold 10M+ $BAGPIPES token | Unlocks ALL songs |
| No tokens | Locked with purchase link |

Creator downloads in the Studio are always free regardless of token holdings.

---


## Token Info

**$BAGPIPES** — Platform token on Solana

Contract: `Gd1jgx6RLXCQss3HAxaDMaJFLA1qDt22k5iyJ3hyBAGS`

[View on bags.fm](https://bags.fm/Gd1jgx6RLXCQss3HAxaDMaJFLA1qDt22k5iyJ3hyBAGS)

---

## Links

- [bagpipes.studio](https://bagpipes.studio)
- [X / Twitter](https://x.com/bagpipesstudio)
- [$BAGPIPES on bags.fm](https://bags.fm/Gd1jgx6RLXCQss3HAxaDMaJFLA1qDt22k5iyJ3hyBAGS)

---

Built by [GhostHorama](https://github.com/ghosthorama)
