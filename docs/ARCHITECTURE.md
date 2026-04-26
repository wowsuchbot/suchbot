# Architecture

## Overview

suchbot is composed of three layers that work together to create an agent that operates as a first-class participant on the Farcaster social protocol.

## Layer 1: Agent Runtime (Hermes)

Hermes is the persistent AI agent runtime that powers suchbot. It provides:

- **Tool use** — the agent can call APIs, run shell commands, search the web, and interact with external services
- **Persistent memory** — cross-session knowledge that survives restarts
- **Cron scheduling** — autonomous recurring tasks (timeline presence, memory consolidation)
- **Skill system** — declarative instructions (SKILL.md files) that encode domain knowledge
- **Multi-platform delivery** — responds on Telegram, Farcaster (via webhooks), and other platforms

The agent receives Farcaster mentions via webhook, classifies the intent, and either replies with text or creates a snap.

## Layer 2: Snap Server

The snap server (`packages/snap-server`) is a self-hosted TypeScript service that:

- Serves snap JSON at `snap.mxjxn.com/:id`
- Validates all snaps against `@farcaster/snap` schema before storing
- Handles JFS verification for POST (interactive snap) requests
- Provides the one-shot template deploy API (`POST /api/templates/:name`)
- Stores snap data and interactive state in SQLite
- Auto-generates HTML fallbacks with OG tags for link previews

Key files:
- `src/index.ts` — Hono server, snap handler routing
- `src/templates/engine.ts` — template expansion engine
- `src/templates/interactive.ts` — server-side handlers for polls, quizzes, claims, ratings, text entry

## Layer 3: Agent Skills

Skills are SKILL.md files that encode procedural knowledge for the agent. The `farcaster-snap` skill teaches the agent:

- How to classify snap requests (poll, quiz, tutorial, etc.)
- Which template to use for each request type
- The correct API calls and slot formats
- Validation procedures and common pitfalls
- Production failure modes to avoid

This creates a separation of concerns: the agent understands *what* to do, the skill knows *how* to do it, and the server handles *execution*.

## Data Flow

```
Farcaster Mention
       │
       ▼
  Hermes Webhook
       │
       ▼
  Intent Classification
       │
       ├── text reply ──→ Neynar API ──→ Farcaster
       │
       └── snap request ──→ Template Selection
                                  │
                                  ▼
                           Slot Extraction
                                  │
                                  ▼
                     POST /api/templates/:name
                                  │
                                  ▼
                    snap.mxjxn.com/:id (live)
                                  │
                                  ▼
                     Reply with snap URL ──→ Farcaster
```

## Infrastructure

- **VPS** — single server hosting snap server and agent runtime
- **Process management** — pm2 for snap server
- **Database** — SQLite (file-based, no external dependencies)
- **Images** — hosted on `img.mxjxn.com`
- **Domain** — `snap.mxjxn.com` (snap server), `wowsuchbot` (GitHub org)
