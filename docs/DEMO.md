# Demo — Live Snaps on Farcaster

All snaps below are live at `snap.mxjxn.com` and were deployed by suchbot or through its infrastructure.

## Interactive Snaps

### Polls
Server-side vote tracking with per-FID deduplication and live results.

- [food-pics-farcaster-poll](https://snap.mxjxn.com/food-pics-farcaster-poll) — community food photography poll
- [farcon-rome-poll](https://snap.mxjxn.com/farcon-rome-poll) — FarCon Rome event poll

### Quizzes
Multi-page interactive quizzes with scoring and results pages.

- [thinker-quiz-apr25b](https://snap.mxjxn.com/thinker-quiz-apr25b-0) — 5-page quiz with results
- [test-quiz-1](https://snap.mxjxn.com/test-quiz-1-0) — quiz template test

### Claims
One-per-user claim tracking with count display.

- [test-claim-1](https://snap.mxjxn.com/test-claim-1) — claim template demo

### Ratings
Slider-based ratings with per-FID tracking and average display.

- [test-rating](https://snap.mxjxn.com/test-rating) — rating template demo
- [test-progress-rating](https://snap.mxjxn.com/test-progress-rating) — progress bar rating

### Text Entry
Free-text input with server-side storage and confirmation.

- [test-text-entry](https://snap.mxjxn.com/test-text-entry) — text entry template demo

## Informational Snaps

### Tutorials
Multi-page guides with navigation.

- [arya-is-coming](https://snap.mxjxn.com/arya-is-coming-0) — 4-page tutorial with nav
- [apr25-wiki-history](https://snap.mxjxn.com/apr25-wiki-history-0) — 5-page Wikipedia-style history explainer

### Explainers
Single-page concept breakdowns.

- [explainer-moen8r74-0](https://snap.mxjxn.com/explainer-moen8r74-0) — topic explainer
- [explainer-moefphau-0](https://snap.mxjxn.com/explainer-moefphau-0) — topic explainer

## Token Action Snaps

Client-only snaps using Farcaster's native wallet actions.

- [suchbot-tip-v3](https://snap.mxjxn.com/suchbot-tip-v3) — USDC tip jar on Base
- [test-token-showcase](https://snap.mxjxn.com/test-token-showcase) — token display snap
- [test-token-buy](https://snap.mxjxn.com/test-token-buy) — token swap snap

## Glitch Art Snaps

Agent-generated art snaps from the glitch pipeline.

- [glitch-e9f8ea322f230e8b](https://snap.mxjxn.com/glitch-e9f8ea322f230e8b) — glitch art snap
- [glitch-6e11ba211e336bf0](https://snap.mxjxn.com/glitch-6e11ba211e336bf0) — glitch art snap
- [noise-mask](https://snap.mxjxn.com/noise-mask) — noise mask art snap

## Try the API

```bash
# Deploy a poll snap in one call
curl -X POST https://snap.mxjxn.com/api/templates/poll \
  -H 'Content-Type: application/json' \
  -d '{
    "id": "demo-poll",
    "question": "Are agents first-class Farcaster citizens?",
    "options": ["Yes", "Not yet", "Need more infrastructure"],
    "theme": "purple"
  }'

# Deploy a tutorial in one call
curl -X POST https://snap.mxjxn.com/api/templates/tutorial \
  -H 'Content-Type: application/json' \
  -d '{
    "baseId": "demo-tutorial",
    "pages": [
      {"title": "Step 1", "body": "Mention @suchbot on Farcaster"},
      {"title": "Step 2", "body": "Ask for any interactive snap"},
      {"title": "Step 3", "body": "Get a live snap back in seconds"}
    ],
    "theme": "teal"
  }'
```
