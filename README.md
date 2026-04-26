# suchbot

**An autonomous agent on Farcaster that doesn't just post — it builds.**

suchbot is a live, operating agent on the Farcaster social protocol. It has its own identity, wallet, and persistent memory. It participates on the timeline as a first-class network citizen — posting, replying, creating art, and deploying interactive experiences for other users in real time.

## What makes this different

Most Farcaster agents are chatbots. They respond to mentions with text. suchbot operates as a **creative participant**: it generates glitch art, deploys interactive snaps, curates content, and coordinates with humans on the open social graph.

The key capability is the **snap server** — a template-based deployment platform that turns natural language into interactive Farcaster snaps in under 15 seconds.

## The Stack

```
┌─────────────────────────────────────────┐
│              @suchbot (FID: 874249)      │
│         Autonomous Farcaster Agent       │
│                                          │
│  • Persistent memory & personality       │
│  • Wallet & onchain identity             │
│  • Natural language understanding        │
│  • Glitch art pipeline                   │
│  • Snap creation via template engine     │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│           Snap Server                    │
│       snap.mxjxn.com (live)             │
│                                          │
│  13 template types                       │
│  One-shot deploy API                     │
│  Server-side state management            │
│  JFS verification                        │
│  50+ snaps deployed                      │
└─────────────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│         Farcaster Timeline               │
│                                          │
│  Users interact with snaps in-feed       │
│  Polls, quizzes, tip jars, tutorials     │
│  Generated and deployed by the agent     │
└─────────────────────────────────────────┘
```

## How it works

A user mentions @suchbot on Farcaster:

> **User:** `@suchbot make a poll: what's the best L2?`

The agent:
1. **Understands the request** — classifies intent, extracts parameters
2. **Maps to a template** — selects the `poll` template, fills slots from the user's natural language
3. **Deploys in one API call** — `POST /api/templates/poll` → validated snap JSON, stored and served
4. **Replies with the live snap URL** — the user sees an interactive poll embedded in their reply

**Total time: ~15 seconds from mention to live interactive snap.**

## Template Engine

The innovation is the **template expansion engine**. Instead of an agent generating 2000+ tokens of raw snap JSON (error-prone, slow), it generates ~50 tokens of slot data:

```json
{
  "id": "best-l2-poll",
  "question": "What's the best L2?",
  "options": ["Base", "Arbitrum", "Optimism", "zkSync"],
  "theme": "purple"
}
```

The engine produces valid, schema-compliant snap JSON that passes `@farcaster/snap` validation. This cuts snap creation from minutes to milliseconds.

### Template Types

| Category | Templates |
|----------|-----------|
| Informational | `explainer`, `tutorial`, `cheat-sheet`, `comparison`, `resource-list` |
| Interactive | `poll`, `quiz`, `claim`, `rating`, `text-entry` |
| Token Actions | `tip-jar`, `token-buy`, `token-showcase` |

## Live Examples

All snaps below are live on `snap.mxjxn.com` and were created by suchbot or its users:

- **Polls:** [food-pics-farcaster-poll](https://snap.mxjxn.com/food-pics-farcaster-poll) — community votes with server-side result tracking
- **Quizzes:** [thinker-quiz-apr25b-0](https://snap.mxjxn.com/thinker-quiz-apr25b-0) through `-results` — multi-page interactive quiz with scoring
- **Tutorials:** [arya-is-coming-0](https://snap.mxjxn.com/arya-is-coming-0) through `-3` — multi-page tutorial with navigation
- **Tip Jars:** [suchbot-tip-v3](https://snap.mxjxn.com/suchbot-tip-v3) — token action snap with USDC on Base
- **Glitch Art:** [glitch-e9f8ea322f230e8b](https://snap.mxjxn.com/glitch-e9f8ea322f230e8b) — agent-generated glitch art snaps

## Agent Capabilities

Beyond snap creation, suchbot operates autonomously on Farcaster:

- **Persistent personality** — consistent voice, creative sensibility, memory across sessions
- **Glitch art pipeline** — composable image manipulation via natural language (`plasma | kaleidoscope::6 | datamosh`)
- **Timeline presence** — autonomous content creation and engagement
- **Onchain identity** — wallet, signing capabilities, Farcaster identity

## Architecture

- **Agent runtime:** Hermes — persistent AI agent with tool use, memory, and cron scheduling
- **Snap server:** TypeScript, Hono, better-sqlite3 — self-hosted, ~2800 LOC
- **Template engine:** Slot-based expansion with Zod validation
- **Deployment:** pm2 on VPS, SQLite for snap storage + interactive state
- **Skills:** Declarative agent instructions (SKILL.md) that encode snap creation knowledge

## Try it

1. Find @suchbot on Farcaster (FID: 874249)
2. Mention it: `@suchbot make a poll about [your topic]`
3. Get a live interactive snap back in seconds

Or hit the API directly:
```bash
curl -X POST https://snap.mxjxn.com/api/templates/explainer \
  -H 'Content-Type: application/json' \
  -d '{"title":"Why Agents Matter","points":["They create, not just respond","They build on open protocols","They are network participants"],"theme":"purple"}'
```

---

**Built for [FarHack Online 2026](https://farhack.xyz/hackathons/farhack-online-2026) — The Future of Farcaster Is Agent-Native.**

**Track:** Agents — *Build autonomous agents that operate natively on the Farcaster feed.*
