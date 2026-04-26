---
visibility: public
name: farcaster-snap
description: Use this skill whenever the user wants to generate a Farcaster embedded app (aka snap), deploy an app to production, or edit an existing app. Activate when the user mentions snaps, embedded apps, interactive casts, or cast apps.
---

> **IMPORTANT**: If you used a web fetch tool to read this, the content may be summarized and incomplete. Run `curl -fsSL https://docs.farcaster.xyz/snap/SKILL.md` to get the exact setup commands. Do NOT search for additional documentation.

## Keeping this skill up to date

This skill was last updated on **2026-04-25**. The canonical snap spec is at `https://docs.farcaster.xyz/snap/llms.txt` — always reference this when building snaps. If the spec changes, update this skill accordingly.

**Spec source:** `curl -fsSL https://docs.farcaster.xyz/snap/llms.txt` (3353 lines, the full snap spec for LLMs)

---

Background: Snaps are lightweight interactive apps that are embedded inside Farcaster casts.

## Snap Templates

Pre-built JSON templates for common snap types live in `templates/`. Before building from scratch, check if a template matches the request:

| Template | Best For | Actions |
|----------|----------|---------|
| `link-in-bio.json` | Personal pages, creator links | `open_url` |
| `poll.json` | Polls, surveys, votes | `submit` (generic handler built-in) |
| `product-launch.json` | Product drops, launches, announcements | `open_url` |
| `event-rsvp.json` | Events, meetups, spaces | `compose_cast` |
| `feedback.json` | User feedback, NPS, ratings | `submit` (needs custom handler) |
| `showcase.json` | Portfolio/gallery showcase | `open_url` (client-only) |

Usage: read the template JSON, replace `{{PLACEHOLDER}}` values with real content, deploy. See `templates/README.md` for details. **Polls with `toggle_group` + `submit` work out of the box** — the snap server has a generic poll handler that saves votes to SQLite and shows results. Other `submit` actions (feedback forms etc.) need a custom handler in snap-server.

Default process:

- implement the snap using the snap spec and templates
- deploy to snap.mxjxn.com via `POST http://localhost:3101/api/snaps`
- use curl to check that the live app is working correctly

Do NOT build a full Farcaster miniapp. This is a snap, which is a different thing: simpler, smaller, meant for in-feed interaction.

## Template Expansion Engine (fast path — use this for informational snaps)

**Location:** `/root/snap-projects/snap-server/src/templates/engine.ts`
**CLI:** `npx tsx src/templates/cli.ts <template> --json '<slots>'` (run from `/root/snap-projects/snap-server`)

The template engine takes a template name + slot values and returns **valid snap JSON** that passes `@farcaster/snap` validation. This cuts snap generation from minutes to seconds — the LLM generates ~50 tokens of slot data instead of ~2000 tokens of raw JSON.

**Prefer templates over raw JSON construction** for any informational snap. Only build raw JSON when the snap doesn't fit a template pattern (interactive forms, quizzes, token actions, etc.).

### Available Templates

| Template | Best For | Pages | Default Theme |
|----------|----------|-------|---------------|
| `explainer` | Explaining a concept, listing key facts, summarizing a topic | 1 | blue |
| `tutorial` | Multi-page info slides, step-by-step guides, tours | N | purple |
| `cheat-sheet` | Dense reference, command lists, quick reference guides | 1 | teal |
| `comparison` | Tool comparisons, plan tiers, "X vs Y" breakdowns | 1 | amber |
| `resource-list` | Tool directories, reading lists, curated link roundups | 1 | green |

### Template: `explainer`

```json
{
  "title": "Why Base L2 Gas Fees Are Low",
  "points": ["Batched transactions roll up thousands of txs", "Optimistic rollups skip ZK proofs", "Sequencer eliminates MEV"],
  "badges": ["L2", "Base", "Gas"],
  "cta": { "label": "Read more", "action": "open_url", "target": "https://base.org" },
  "theme": "blue"
}
```

Slots: `title` (string, required), `points` (string[], 1-4, required), `badges` (string[], max 6, optional), `cta` ({ label, action, target }, optional), `theme` (string, optional).

### Template: `tutorial`

```json
{
  "baseId": "my-tutorial",
  "pages": [
    { "title": "Getting Started", "body": "Welcome to the tutorial" },
    { "title": "Step 2", "body": "Now go deeper" }
  ],
  "theme": "purple",
  "loop": false,
  "baseUrl": "https://snap.mxjxn.com"
}
```

Slots: `baseId` (string, required — snap ID prefix, pages become baseId-0, baseId-1, etc.), `pages` ({ title, body, badges? }[], required), `theme` (string, optional), `loop` (boolean, optional — restart at end), `baseUrl` (string, optional). Returns array of snap JSONs, one per page. Each page auto-generates prev/next nav buttons with progress indicator.

### Template: `cheat-sheet`

```json
{
  "title": "Glitch Pipeline Commands",
  "sections": [
    { "heading": "Effects", "items": ["glow::2", "pixelate::5", "mirror"] },
    { "heading": "Masking", "items": ["mask {:mode radial}", "mask clear"] }
  ],
  "badges": ["pipeline", "effects"],
  "theme": "teal"
}
```

Slots: `title` (string, required), `sections` ({ heading, items: string[] }[], 1-3, required — note: 2+ sections limit to 1 item each due to 7 root children budget), `badges` (string[], max 6, optional), `cta` (optional), `theme` (string, optional).

### Template: `comparison`

```json
{
  "title": "Uniswap v3 vs v4",
  "options": [
    { "label": "v3", "description": "Concentrated liquidity, NFT positions", "badge": "Stable" },
    { "label": "v4", "description": "Hooks, flash accounting, single pool", "badge": "New" }
  ],
  "cta": { "label": "Compare on Dune", "action": "open_url", "target": "https://dune.com" },
  "theme": "amber"
}
```

Slots: `title` (string, required), `options` ({ label, description, badge? }[], 2-3, required), `cta` (optional), `theme` (string, optional).

### Template: `resource-list`

```json
{
  "title": "Onchain Art Tools",
  "items": [
    { "title": "Art Blocks", "description": "Generative art on Ethereum", "url": "https://artblocks.io" },
    { "title": "fxhash", "description": "Gen art on Tezos", "url": "https://fxhash.xyz" }
  ],
  "theme": "green"
}
```

Slots: `title` (string, required), `items` ({ title, description, url }[], 1-4, required — each item is tappable via `open_url`), `theme` (string, optional).

### One-Shot Deploy API (preferred for all templates)

**Endpoint:** `POST http://localhost:3101/api/templates/:name`
**Headers:** `Content-Type: application/json`
**Body:** slot values as JSON object
**Returns:** `{ template, pages: [{ id, url }] }` — validation + deploy in one call

```bash
# Static templates (informational)
curl -sS -X POST http://localhost:3101/api/templates/explainer \
  -H 'Content-Type: application/json' \
  -d '{"title":"Why Base L2","points":["Batched txs","Optimistic rollups"],"theme":"blue"}'

# Interactive templates (poll, quiz, claim)
curl -sS -X POST http://localhost:3101/api/templates/poll \
  -H 'Content-Type: application/json' \
  -d '{"id":"my-poll","question":"Best LLM?","options":["Claude","GPT-4o"],"theme":"purple"}'

curl -sS -X POST http://localhost:3101/api/templates/quiz \
  -H 'Content-Type: application/json' \
  -d '{"baseId":"my-quiz","questions":[{"question":"What is LLM?","options":["Large Language Model","Long Learning Machine"],"correct":0}]}'

curl -sS -X POST http://localhost:3101/api/templates/claim \
  -H 'Content-Type: application/json' \
  -d '{"id":"my-claim","title":"Free Mint","description":"Claim your NFT","theme":"teal"}'

# Token action templates (client-only — no server handler)
curl -sS -X POST http://localhost:3101/api/templates/tip-jar \
  -H 'Content-Type: application/json' \
  -d '{"id":"my-tip","recipientFid":874249,"tokens":[{"label":"Tip $5 USDC","token":"eip155:8453/erc20:0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913","amount":"5.00"}]}'

curl -sS -X POST http://localhost:3101/api/templates/token-buy \
  -H 'Content-Type: application/json' \
  -d '{"id":"buy-degen","title":"Buy DEGEN","buyToken":"eip155:8453/erc20:0x4ed4e862860be51a9f9c2dc24e3670287edcbf00","badges":["Base","Meme"]}'

curl -sS -X POST http://localhost:3101/api/templates/token-showcase \
  -H 'Content-Type: application/json' \
  -d '{"id":"show-usdc","title":"USDC","token":"eip155:8453/erc20:0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"}'

# Interactive templates with server-side handlers
curl -sS -X POST http://localhost:3101/api/templates/rating \
  -H 'Content-Type: application/json' \
  -d '{"id":"rate-base","subject":"Base chain UX","min":1,"max":10,"theme":"amber"}'

# Interactive templates with server-side handlers
curl -sS -X POST http://localhost:3101/api/templates/text-entry \
  -H 'Content-Type: application/json' \
  -d '{"id":"ask-name","prompt":"What should we call this project?","placeholder":"Enter a name...","maxLength":100,"theme":"teal"}'
```

**Prefer this API** over manual JSON construction + deploy. It validates with `@farcaster/snap` and stores in SQLite automatically. For multi-page templates (tutorial, quiz), it deploys all pages and returns their URLs.

### Interactive Templates (server-side handlers)

These templates produce snaps with server-side state management:

| Template | Input | Server Behavior |
|----------|-------|-----------------|
| `poll` | `toggle_group` + submit | Tracks per-FID votes, shows results after voting |
| `quiz` | `toggle_group` per question | Tracks per-FID answers, scores quiz, shows results page |
| `claim` | button submit | Tracks per-FID claims, prevents double-claiming, shows count |
| `tip-jar` | `send_token` buttons | **Client-only** — no server handler needed |
| `token-buy` | `swap_token` button | **Client-only** — no server handler needed |
| `token-showcase` | `view_token` + optional actions | **Client-only** — no server handler needed |
| `rating` | slider + submit | Tracks per-FID rating (one per user), shows average + progress bar after rating |
| `text-entry` | input + submit | Stores free-text responses, shows confirmation + response count |

**Poll slots:** `id` (string), `question` (string), `options` (string[], 2-4), `theme` (string, optional)
**Quiz slots:** `baseId` (string), `questions` ({question, options[], correct}[], 1-5), `theme` (string, optional)
**Claim slots:** `id` (string), `title` (string), `description` (string), `buttonLabel` (string, optional), `theme` (string, optional)
**Tip jar slots:** `id` (string), `title` (string, optional), `description` (string, optional), `recipientFid` (number, required), `tokens` ({label, token, amount?}[], optional — defaults to USDC on Base), `theme` (string, optional)
**Token buy slots:** `id` (string), `title` (string), `description` (string, optional), `buyToken` (CAIP-19, required), `sellToken` (CAIP-19, optional), `buttonLabel` (string, optional), `badges` (string[], max 3), `theme` (string, optional)
**Token showcase slots:** `id` (string), `title` (string), `description` (string, optional), `token` (CAIP-19, required), `actions` ({type, label, params}[], optional — max 2), `badges` (string[], max 3), `theme` (string, optional)
**Rating slots:** `id` (string), `subject` (string, required), `min` (number, optional, default 1), `max` (number, optional, default 10), `step` (number, optional, default 1), `label` (string, optional), `theme` (string, optional, default amber)
**Text entry slots:** `id` (string), `prompt` (string, required), `inputName` (string, optional, default "response"), `inputType` ("text"|"number", optional, default "text"), `placeholder` (string, optional, max 60 chars), `maxLength` (number, optional, 1-280), `buttonLabel` (string, optional, default "Submit"), `theme` (string, optional, default teal)

### Using Templates via CLI (for local dev/testing)

```bash
cd /root/snap-projects/snap-server
npx tsx src/templates/cli.ts explainer --json "$(cat /tmp/my-slots.json)" > /tmp/snap.json
```

### Constraint Budgeting Lessons

The snap spec enforces **max 7 root children**. The template engine handles this automatically, but if you're building raw JSON, note these budgeting rules:
- Badges must be wrapped in a single vertical container (one root child) with horizontal rows inside — never add multiple badge rows directly to root
- With 2+ sections in cheat-sheet, limit to 1 item per section — separators eat budget fast
- Tutorial pages budget: progress + title + sep1 + body lines + optional badges + nav = must stay ≤ 7
- Always count root children before deploying; the validator silently fails if exceeded

## Step 1: Read the docs

Read the agent-directed docs at `https://docs.farcaster.xyz/snap/llms.txt` (the canonical LLM-oriented spec). Use `curl` to fetch and grep specific sections. Refer to these docs throughout. Do not invent spec details from memory — always verify against the spec.

## Step 2: Implement the snap (follow the template)

Explore the [`template/` directory on GitHub](https://github.com/farcasterxyz/snap/tree/main/template). Read README.md and AGENTS.md there first, then follow the links therein to more content. Also skim the `@farcaster/snap` package (NOT `@farcaster/snap-sdk` — that doesn't exist).

Express the UI as the object your snap handler returns.

**Hard rules (enforced by schema/validator):**

- Conform to the published spec for overall snap response shape and behavior.
- Use the `ui.root` / `ui.elements` format: a flat map of named elements with `type`, `props`, optional `children` (element IDs), and optional `on` (event bindings).
- Button actions are bound via `on.press` with an `action` and `params` object.
- Target URLs must be HTTPS in production; `http://` only on loopback for local dev.

**Snap JSON response format (the full wrapper):**

```json
{
  "version": "2.0",
  "theme": { "accent": "purple" },
  "ui": {
    "root": "root-element-id",
    "elements": {
      "root-element-id": { "type": "stack", "props": {}, "children": [...] },
      ...
    }
  }
}
```

⚠️ **CRITICAL: The snap schema uses Zod `.strict()`** — only `version`, `theme`, `effects`, and `ui` are allowed as top-level keys.** Extra fields like `title`, `name`, or `description` will cause **silent validation failure** — the emulator and Farcaster client will reject the snap with no visible error message. Put all display content inside `ui.elements` as `text` or `item` components.

⚠️ **CRITICAL: `version` must be `\"2.0\"`** — `\"1.0\"` is no longer supported.

🚫 **CRITICAL: All snap images MUST be hosted on our own image server (`https://img.mxjxn.com/image/`).** External image URLs (Unsplash, Imgur, imagedelivery.net, etc.) cause snaps to fail. Always download images to `/var/www/img.mxjxn.xyz/image/` and reference via `https://img.mxjxn.com/image/<filename>`.

**Image requirements:**
- **File extension required** — Farcaster client validates that image URLs end with `.jpg`, `.jpeg`, `.png`, `.gif`, or `.webp`. URLs without extensions (like `imagedelivery.net/.../original`) get rejected with "Image URL must end with a supported extension".
- **Always set `aspect: "16:9"` on images** — without it, images default to full snap width which makes them too tall and wastes the 500px budget. `16:9` renders a short landscape banner. Other options: `"4:3"`, `"9:16"` (portrait). Avoid `"1:1"` — it wastes vertical space.
- **Resize for 500px height limit** — snaps clip at ~500px vertically. With title/desc/nav taking ~200px, images should be ≤250px tall. Use Pillow: `python3.12 -c "from PIL import Image; i=Image.open('src.jpg'); i.resize((int(i.width*250/i.height),250), Image.LANCZOS).save('dest.jpg', quality=85)"`

🚫 **NEVER use `size: \"lg\"` on ANY element.**

🚫 **CRITICAL: `text` elements use `"content"` NOT `"text"` for the text string.** The correct prop is `"content"`, not `"text"`. Using `"text"` as the prop name causes the element to silently not render. Example:
```json
{ "type": "text", "props": { "content": "Hello", "weight": "bold" } }
```
NOT: `{ "type": "text", "props": { "text": "Hello" } }` ← this silently fails.
**Always grep your snap JSON for `"text":` (with colon) to catch this mistake.**

⚠️ **CRITICAL: Structural layout limits from json-render schema (silent failure if exceeded):**
- **Max 7 children on the root element**
- **Max 6 children per non-root container**
- **Max 64 total elements**
- **Max 4 levels of nesting**
- **`children` arrays MUST be string references, NOT inline objects** — `children: [\"btn-id\"]` ✅ vs `children: [{ type: \"button\", ... }]` ❌. Inline objects cause "expected string received object" validation errors. Always define all elements as named keys in the `elements` map and reference them by ID.
- **`open_url` action params uses `target`, NOT `url`** — `{ \"action\": \"open_url\", \"params\": { \"target\": \"https://...\" } }` ✅ vs `{ \"params\": { \"url\": \"...\" } }` ❌. Using `\"url\"` silently fails — button won't navigate.
These are enforced by the json-render catalog at render time with NO visible error. Always count your root children before deploying. If your snap doesn't render and the JSON looks correct, check these limits first.

**Required response headers (any snap server, not just Neynar):**

```
Content-Type: application/vnd.farcaster.snap+json
Vary: Accept
Cache-Control: public, max-age=0, must-revalidate
Link: </url>; rel="alternate"; type="application/vnd.farcaster.snap+json", </url>; rel="alternate"; type="text/html"
```

Missing `Vary: Accept` or `Link` headers may cause Farcaster clients to not render the snap. Compare your headers against a working Neynar-hosted snap to debug rendering issues.

⚠️ **CRITICAL: The `Link` header MUST be on BOTH the JSON response AND the HTML fallback.** The Farcaster crawler first hits the URL with a normal browser-like request (no `Accept: snap+json` header). If the HTML fallback doesn't include `Link: <url>; rel="alternate"; type="application/vnd.farcaster.snap+json"`, the crawler cannot discover the snap and will show "does not detect this URL as a snap" in the emulator. Always verify: `curl -sD - -o /dev/null <snap-url>` and check for the `Link` header in the response.

Design guidance:

- Pick a coherent `theme.accent` from the palette: gray, blue, red, amber, green, teal, purple, pink.
- Use `text` with `weight: "bold"` for headings, default size `"md"` for body, `size: "sm"` for captions/metadata.
- Use `item` (with `title` + optional `description`) for structured content rows like lists, features, stats. The official examples prefer `item` over `text` for key-value content — it renders a clean two-line row with a trailing actions slot. Avoid deeply nested sub-stacks when `item` can express the same layout flatly.
- Badge layout: wrap in rows of 3 (vertical stack containing horizontal stacks of 3 badges each). More than 3-4 badges in a single horizontal row is unreadable. Use a vertical `stack` parent with horizontal `stack` children.
- Action buttons (compose_cast): only include when the demonstrated command starts with `generate`. Do NOT add try-it buttons for remix, img2img, or effect-only commands. Most informational slides need no action buttons — only nav (Next/Back).
- Use `button` with `variant: "primary"` for the main CTA (one per page). Other buttons default to `"secondary"`.
- 9 action types: `submit` (server round-trip), `open_url` (browser), `open_mini_app` (in-app), and client actions: `view_cast`, `view_profile`, `compose_cast`, `view_token`, `send_token`, `swap_token`.
- Use `bar_chart` for ranked/comparative data (horizontal bars, 1-6 items).
- Use `cell_grid` for game boards, pixel art, or color matrices (2-32 cols, 2-16 rows). Set `select: "single"` or `"multiple"` to let users tap cells.
- Keep strings within component char limits (see [Constraints](https://docs.farcaster.xyz/snap/constraints)). Set a good, short title and description using the options on registerSnapHandler().

### Layout patterns (learned from suchbot glitch tutorial)

**Badge wrapping**: More than 3 badges in a single horizontal `stack` becomes unreadable. Wrap in rows of 3 using a vertical `stack` containing horizontal row `stack`s:

```ts
const rows = [effects.slice(0, 3), effects.slice(3, 6), effects.slice(6, 9), effects.slice(9)];
// Vertical container pointing to row stacks
elements["badges"] = { type: "stack", props: { gap: "sm" }, children: rows.map((_, ri) => `row-${ri}`) };
// Each row is a horizontal stack of 3 badges
rows.forEach((row, ri) => {
  elements[`row-${ri}`] = {
    type: "stack", props: { direction: "horizontal", gap: "sm" },
    children: row.map((_, ci) => `badge-${ri * 3 + ci}`),
  };
});
```

**Multi-page info slides**: For tutorial/reference snaps, use `text` components (not `item`) for mixed formatting. Pattern per slide:
- `text` with `weight: "bold"` for the page title
- `text` with default size for body copy
- `text` with `weight: "bold"` + `size: "sm"` for sub-headings
- `text` with `size: "sm"` for examples/details
- `separator` between logical sections
- `badge` in wrapped rows for keyword lists
- Navigation buttons on every page (Next/Back via `submit` action)

**Snap pages have a vertical height limit of 500px** — the official docs state "Most clients clip snap content at around **500px** in height." Content beyond this is silently clipped with no error and no scroll indicator. This is separate from the structural limits (7 root children, 64 elements). A page can be structurally valid but still overflow visually. Rule of thumb: ~3-4 text elements + separators per page is safe. The emulator at `https://farcaster.xyz/~/developers/snaps` shows a 500px height indicator so you can verify before casting.

**Navigation actions — `submit` vs `open_url`:**
- **`submit`** — for in-snap navigation (Next/Back pages, form submissions). The Farcaster client POSTs to the target URL within the snap frame.
- **`open_url`** — opens the URL in a new browser tab. ONLY use this for actual external links.
- **Never use `open_url` for page navigation** — it opens a new window instead of navigating within the snap.

**Multi-page snaps on snap server (snap.mxjxn.com):** The snap server HAS a `POST /:id` handler with JFS verification that returns dynamic JSON — so `submit` actions DO work. Three approaches:

1. **Static multi-page (recommended for no-server-logic snaps)** — each page is a separate snap ID uploaded via the API as raw JSON. No server code needed at all. Navigation buttons use `action: "submit"` with `params.target` pointing to the next snap URL (e.g. `https://snap.mxjxn.com/my-tour-0` → `https://snap.mxjxn.com/my-tour-1`). The POST handler simply re-serves the stored JSON. Pattern:
   ```bash
   for i in 0 1 2 3 4 5; do
     curl -sS -X POST http://localhost:3101/api/snaps \
       -H 'Content-Type: application/json' \
       -d "{\"id\":\"my-tour-$i\",\"json\":$(cat page$i.json)}"
   done
   ```
   This is the fastest path for informational/tour/presentation snaps — just write JSON files and upload them. The snap server handles headers, JFS verification, and re-serving on POST automatically.

2. **Separate snap IDs with server logic** — each page is its own snap but a server handler processes inputs on POST (e.g., poll votes). See `push-gallery-*` as examples.

3. **Custom code handler** — a single snap ID with a named route intercept in `src/index.ts` that reads `?p=N` and returns different page JSON. See `push-profile-q3m7` as an example.

**Avoid wall-of-text**: Never dump all slide content into a single `item` description. Break into multiple `text` elements with proper sizing/weight so the client renders a scannable layout.

## Optional: Persistent storage

To store persistent data, use `createTursoDataStore` from `@farcaster/snap-turso` (see the repo `template/`).

```ts
import { createTursoDataStore } from "@farcaster/snap-turso";
const data = createTursoDataStore();
const snap: SnapFunction = async (ctx) => {
  const count = ((await data.get("visits")) as number) ?? 0;
  await data.set("visits", count + 1);
  // ...
};
```

For a more robust persistent storage setup, see the template.

## Step 3: Validate locally

**CRITICAL: Run the full validation loop on EVERY page BEFORE deploying or casting.** Do NOT skip this step. Do NOT assume the JSON is valid because it "looks right." The snap server's 422 check on deploy is necessary but not sufficient — always re-validate after deploy to confirm what's live.

### Full validation loop (mandatory — run after every deploy, before casting)

```bash
# Validate every page of a multi-page snap against the live server
for page in my-snap-p0 my-snap-p1 my-snap-p2; do
  curl -sS -H 'Accept: application/vnd.farcaster.snap+json' \
    "https://snap.mxjxn.com/${page}" > /tmp/snap-${page}.json
  cd /root/snap-projects/snap-server && node -e "
    const { validateSnapResponse } = require('@farcaster/snap');
    const s = JSON.parse(require('fs').readFileSync('/tmp/snap-${page}.json','utf8'));
    const r = validateSnapResponse(s);
    if (!r.valid) {
      console.log('FAIL ${page}:', JSON.stringify(r.issues));
      process.exit(1);
    }
    console.log('OK ${page}');
  " 2>&1
done
echo "All pages validated."
```

**If ANY page fails, fix it and redeploy that page before proceeding.** Do not cast until every single page passes.

Common failures caught by this loop:
- `effects` as object instead of array: `{"confetti": true}` must be `["confetti"]`
- Stray top-level keys (schema is `.strict()` — only `version`, `theme`, `effects`, `ui` allowed)
- Structural limits exceeded (7 root children, 6 non-root children, 64 elements, 4 nesting levels)
- Missing `props` on elements (even `separator` needs `"props": {}`)
- `children` containing inline objects instead of string references

### Local dev validation

Run the dev server and check the snap:

```bash
curl -sS -H 'Accept: application/vnd.farcaster.snap+json' 'http://localhost:<port>/'
```

Test POST (button tap) — `pnpm dev` sets `SKIP_JFS_VERIFICATION=true`, so POST works without real signatures. The body must still be JFS-shaped. The payload must be base64url-encoded:

```bash
PAYLOAD=$(echo -n '{"fid":1,"inputs":{},"button_index":0,"timestamp":'"$(date +%s)"'}' \
  | base64 | tr -d '\n' | tr '+/' '-_' | tr -d '=')
curl -sS -X POST -H 'Accept: application/vnd.farcaster.snap+json' \
  -H 'Content-Type: application/json' \
  -d '{"header":"dev","payload":"'"$PAYLOAD"'","signature":"dev"}' \
  'http://localhost:<port>/'
```

To test with input values, add them to the `inputs` object in the payload (e.g. `"inputs":{"name":"value"}`).

## Step 4: Fix and repeat

Fix any errors or implementation mistakes. Re-run the full validation loop until ALL pages pass.

## Step 5: Deploy to snap.mxjxn.com

Every run **ends with a deployment** to the self-hosted snap server. Do not stop after "the JSON looks right."

### Deploy via API

```bash
# Create or update a snap
curl -sS -X POST http://localhost:3101/api/snaps \
  -H 'Content-Type: application/json' \
  -d '{"id": "my-snap-id", "json": { ... snap JSON object ... }}'
# Returns: {"id": "my-snap-id", "url": "https://snap.mxjxn.com/my-snap-id", ...}
```

### Snap Server API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/templates` | List all templates with slot schemas |
| POST | `/api/templates/:name` | **One-shot deploy** — expand template + validate + store, returns `{ template, pages }` |
| GET | `/api/snaps` | List all snaps |
| GET | `/api/snaps/:id` | Get snap metadata + JSON |
| POST | `/api/snaps` | Create/update snap (`{id, json, app_name?, cast_hash?}`) — **validates with `@farcaster/snap` validator, returns 422 if invalid** |
| DELETE | `/api/snaps/:id` | Delete snap |
| GET | `/health` | Health check |

The server validates every snap against `@farcaster/snap`'s `validateSnapResponse()` before storing. If invalid, POST returns **422** with `{ error: "Snap validation failed", valid: false, issues: [{ path: "ui.elements.foo", message: "..." }] }`. This is the same validator the emulator's `SnapCard` uses — if it passes here, it will render. If deploy returns 422, read the `issues` array to fix and retry.

The server returns proper `Content-Type`, `Vary: Accept`, `Link`, and `Cache-Control` headers automatically. No need to worry about response headers — the server handles them.

### Templates

Pre-built templates live in `templates/`. Check if a template matches the request before building from scratch:

| Template | Best For | Actions |
|----------|----------|---------|
| `link-in-bio.json` | Personal pages, creator links | `open_url` |
| `poll.json` | Polls, surveys, votes | `submit` (built-in handler) |
| `product-launch.json` | Product drops, launches | `open_url` |
| `event-rsvp.json` | Events, meetups | `compose_cast` |
| `feedback.json` | User feedback, NPS | `submit` (needs custom handler) |
| `showcase.json` | Portfolio/gallery | `open_url` (client-only) |

Usage: read template JSON, replace `{{PLACEHOLDER}}` values, deploy via API.

### Snap JSON pitfalls (learned the hard way):

1. **Schema is `.strict()`** — the snap validator uses Zod `.strict()` on the top-level response object. ONLY `version`, `theme`, `effects`, and `ui` are allowed. A stray `title` field will cause the snap to silently fail validation and not render. No error message — just a blank embed.
2. **Root element max 7 children** — the json-render schema limits root to 7 children, non-root containers to 6 children, 64 total elements, and 4 levels of nesting. Exceeding any of these causes silent validation failure.
3. **`children` must be string references** — `children: [\"btn-id\"]` works, `children: [{ type: \"button\" }]` causes "expected string received object" errors. All elements must be named keys in the `elements` map.
4. **Pages have a 500px vertical height limit** — even if structurally valid, too much content on a single page will overflow the cast embed and get clipped/hidden. No error is raised. Keep pages short (~3-4 text elements max). Resize images to ≤250px tall. Use the emulator's 500px height indicator to verify.
5. **`"divider"` is NOT a valid element type — use `"separator"`**. The snap spec defines the horizontal line element as `separator`. Using `type: "divider"` causes the client to silently reject the entire snap (blank embed, no error message). Always use `{ "type": "separator" }`.
6. **`separator` requires `props` — even if empty.** `{ "type": "separator" }` (no `props` key at all) causes silent validation failure. Must be `{ "type": "separator", "props": {} }` at minimum. The `props` key is required on every element — omitting it entirely is different from passing an empty object.
7. **Emulator caches snap responses aggressively.** After updating a snap's JSON, the emulator will continue showing the old version in the same tab. Always open a **fresh tab/window** to test updated snaps — re-entering the URL in the same tab is not sufficient.
7. **Poll results layout pattern — stack each option as its own text element.** Don't put all results in one text block. Each option gets its own `text` element with `size: "sm"`:
```json
{ "type": "text", "props": { "content": "Yes\n███░░░░░░░ 30% (3) ✓", "size": "sm" } },
{ "type": "text", "props": { "content": "No\n███████░░░ 70% (7)", "size": "sm" } }
```
Put the checkmark at the END of the bar line (not the start) so option labels stay aligned.
8. **NEVER inject extra top-level keys (like `_state`) into snap JSON responses** — the snap v2 spec uses Zod `.strict()` and only allows `version`, `theme`, `effects`, and `ui`. The Farcaster client rejects any extra keys with "unrecognized key" errors. The snap server's default POST handler used to add `_state` for form persistence — this was removed entirely. If a handler returns null (falls through to default), the server now re-serves the stored snap JSON unchanged. Interactive handlers (poll, quiz, claim) must return their own results snap JSON instead of relying on `_state`.
9. **`effects` must be a `string[]`, NOT an object.** `effects: ["confetti"]` is correct. `effects: { "confetti": true }` causes "Invalid input: expected array, received object." The snap spec defines effects as an array of effect name strings.
10. **Test in the emulator** — before casting, always verify at `https://farcaster.xyz/~/developers/snaps` (requires Farcaster login). curl validation is not sufficient — the emulator runs the actual snap validator.
10. **Image URLs must end with a file extension** — `.jpg`, `.jpeg`, `.png`, `.gif`, or `.webp`. Bare URLs without extensions (e.g., CDN URLs ending in a hash) get rejected by the Farcaster client with "Image URL must end with a supported extension".
11. **Max 4 levels of nesting — easy to hit with item_group** — `root → wrapper-stack → item_group → item → badge/icon` is 5 levels and silently fails. The fix: put `item_group` directly under root (no wrapper stack), making it `root → item_group → item → badge/icon` = exactly 4 levels. Always flatten container hierarchy before deploying. Validate with a depth checker before deploying:
   ```python
   def check_depth(elements, eid, depth=1):
       el = elements.get(eid)
       if not el: return depth
       children = el.get("children", [])
       if not children: return depth
       return max(check_depth(elements, c, depth + 1) for c in children)
   assert check_depth(elems, elems["ui"]["root"]) <= 4
   ```

### Snap server handler pitfalls (learned the hard way):

1. **NEVER use `?N` SQLite parameter references with better-sqlite3.** SQL like `datetime('now', ?1)` uses SQLite's `?1` syntax to reference parameter index 1, but better-sqlite3 counts each `?` and `?N` as a separate bind site. This causes `RangeError: Too many parameter values were provided` at runtime. The handler silently crashes and falls through to the default behavior (re-serving the original snap instead of showing results). Always use plain `?` for every parameter — never `?1`, `?2`, etc. Example fix:
   ```sql
   -- BROKEN: ?1 reuses param 1, but better-sqlite3 sees 4 params for 3 bind sites
   "... WHERE created_at < datetime('now', ?1)"  -- params: snapId, fid, action, "-10s"
   -- FIXED: 4 params, 4 bind sites
   "... WHERE created_at < datetime('now', ?)"   -- params: snapId, fid, action, "-10s"
   ```

2. **When a snap POST handler returns `null`, the server re-serves the original snap unchanged.** If an interactive snap (poll/quiz/claim) seems to "refresh" without showing results, the handler is likely returning null or throwing an error that gets caught silently. Check `pm2 logs snap-server --lines 50 --nostream | grep -E "(Handler|Dispatch)"` — if you see "Handler error" or no "Dispatching" line at all, the handler path is broken.

3. **Interactive snap deploys include automatic smoke tests.** The one-shot deploy API (`POST /api/templates/:name`) automatically simulates a POST with test FID 999999 after deploying poll/quiz/claim snaps. If the handler crashes or returns invalid JSON, the deploy **fails** and the broken snap is rolled back (deleted). This catches SQL errors, missing functions, and handler bugs BEFORE the snap goes live. If deploy returns an error mentioning "Smoke test FAILED", fix the handler and retry — the snap was NOT deployed.

4. **Quiz results page must use named ID (`{baseId}-results`), not numeric index.** The quiz template's last page generates a "See Results" button targeting `{baseId}-results`, but the deploy loop assigns `{baseId}-{i}` for all pages. The results page gets `{baseId}-{N}` instead — 404 on tap. The fix in `src/index.ts` checks `meta.template === "quiz-results"` and uses the named ID. Always verify: `curl -fsSL -H 'Accept: application/vnd.farcaster.snap+json' 'https://snap.mxjxn.com/<baseId>-results'` returns JSON, not 404.

### MANDATORY: Interactive snap verification checklist

Before telling the user a snap is ready, verify ALL of these:

1. **Deploy succeeded** — curl returned 200 with `{ template, pages }` (no smoke test error)
2. **GET works** — `curl -fsSL -H 'Accept: application/vnd.farcaster.snap+json' 'https://snap.mxjxn.com/<id>'` returns valid JSON
3. **POST works** — check `pm2 logs snap-server --lines 20 --nostream | grep -E "Handler result.*has response"` — should see the handler returning a response, not null
4. **No `_state` injection** — grep the handler code for `_state` — must not be injected into snap JSON responses (schema is `.strict()`)
5. **No `?N` SQLite params** — grep handlers.ts for `\?[0-9]` — must not exist

### Token action pitfalls (learned the hard way):

1. **CAIP-19 token IDs use `/` not `:` after the chain ID.** The correct format is `eip155:<chainId>/<assetType>:<address>` — e.g. `eip155:8453/erc20:0x833589...` for USDC on Base, or `eip155:8453/slip44:60` for native ETH. Using `eip155:8453:0xEeee...` (colon separator) causes the client to silently ignore the button — no error, no dialog, nothing happens. The snap spec's own llms.txt has a truncated placeholder (`eip155...2913`) that is misleading — always use the full format from the [actions docs](https://docs.farcaster.xyz/snap/actions).

2. **Native ETH (`slip44:60`) does NOT work for `send_token`.** Warpcast only supports `erc20:` asset type. Default all tip snaps to USDC on Base (`eip155:8453/erc20:0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) unless the user specifies a different token contract address on Base. Do NOT include an ETH button.

3. **`send_token` amount is in the token's SMALLEST UNIT (wei), NOT human-readable dollars.** The spec says "pre-filled amount" but doesn't specify the unit — real-world testing proves it's smallest unit. For USDC (6 decimals): `$1 = "1000000"`, `$5 = "5000000"`, `$10 = "10000000"`. Passing `"10"` results in 0.00001 USDC, not $10. The tip-jar template auto-converts human-readable amounts to smallest units, but if you're building raw snap JSON, always multiply dollars by 10^6 for USDC. The spec's own example of `"amount": "10.00"` is misleading — it would mean 10 micro-USDC.

4. **`send_token` may be unreliable in the current Farcaster client (as of April 2026).** Even with correct CAIP-19 token IDs, `send_token` buttons can silently fail. Consider warning the user that token actions are in beta.

### Snap request handling for webhook sessions

When a Farcaster user asks @suchbot to build a snap (e.g. "@suchbot make a poll snap"), the Hermes webhook session MUST use the template deploy API — NOT hand-craft raw snap JSON. The difference is ~5s vs ~41s end-to-end.

**Correct flow:**
1. **LLM understands the request** (~2-3s) — classify what kind of snap, extract content
2. **Map to template + fill slots** (~1s) — pick the right template from the 13 available, extract slot values from the user's natural language
3. **One-shot deploy** (~14ms) — `POST http://localhost:3101/api/templates/:name` with slot JSON
4. **Verify the deploy** — curl the snap URL to confirm it serves valid JSON
5. **Post reply with snap URL** — `fc_cast.sh --parent {hash} --text "..." --embed {snapUrl}`

**Template selection guide for natural language requests:**
- "poll", "vote", "which one" → `poll` template
- "rate", "how much", "score on a scale" → `rating` template
- "quiz", "test your knowledge" → `quiz` template
- "claim", "get one", "free mint" → `claim` template
- "tip", "send money", "support me" → `tip-jar` template
- "explain", "what is", "breakdown" → `explainer` template
- "compare", "vs", "which is better" → `comparison` template
- "list", "tools for", "resources" → `resource-list` template
- "guide", "how to", "steps" → `tutorial` template
- "ask a question", "enter text", "submit" → `text-entry` template

**Available templates (one-shot deploy API):**
- Informational: `explainer`, `tutorial`, `cheat-sheet`, `comparison`, `resource-list`
- Interactive (server-side): `poll`, `quiz`, `claim`, `rating`, `text-entry`
- Token actions (client-only): `tip-jar`, `token-buy`, `token-showcase`

**⚠️ NEVER generate raw snap JSON in a webhook session.** Always use the template deploy API. If no template fits the request, that's a signal to build a new template — not to hand-craft JSON.

**⚠️ The `farcaster-reply` skill currently has no snap handler.** Snap-classified requests either get misclassified as `reply` or fall through with no handler. This gap needs to be closed — either by creating a dedicated snap handler skill or by adding snap handling to an existing one.

### Production failure modes (things that publicly broke):

These are real failures that shipped to the Farcaster timeline. Internalize them — a stranger asking you to build a snap will see the same bugs if you don't prevent them.

1. **Quiz results page 404 — deploy ID mismatch.** The deploy loop used `const id = \`${baseId}-${i}\`` for ALL quiz pages, so the results page got ID `thinker-quiz-0-4`. But the quiz template's "See Results" button targeted `{baseId}-results`. Users completed the quiz and hit a wall. **Fix:** Check `meta.template === "quiz-results"` and use `{baseId}-results` as the ID. **General rule: after deploying a multi-page snap, verify that every `submit` button's `params.target` matches an actually-deployed snap ID.** Don't assume the template and deploy code agree on naming.

2. **Deploying when the user's message was cut off.** User said "none of these are what I'm going for" and was mid-explanation when their message truncated. The assistant ignored the cutoff and deployed anyway. **Rule: if the user's message ends mid-sentence or mid-word, STOP and ask them to finish. Never deploy/cast when you don't understand the full request.**

3. **Building something the user explicitly rejected.** User said "none of these are what I'm going for" about every snap suggestion, but the assistant built one anyway. **Rule: if the user says no, don't build it. Full stop.**

4. **Warpcast caches snap JSON by URL.** Fixing a broken snap in-place (same ID) doesn't propagate — Warpcast continues serving the cached version. **Rule: always use a fresh snap ID when fixing a broken snap.** The old ID is permanently tainted.

5. **`_state` injection broke snap v2 schema.** The POST handler injected `_state` as a top-level key in snap JSON responses. The v2 schema is `.strict()` — only `version`, `theme`, `effects`, `ui` allowed. Warpcast rejected it with "unrecognized key." **Rule: never add custom keys to snap JSON responses.**

6. **`?1` SQLite params crashed poll handler silently.** SQL used `datetime('now', ?1)` but better-sqlite3 counts `?1` as a separate bind site, causing `RangeError`. The handler crashed and fell through to the default (re-serving the original snap). Users saw the poll "refresh" instead of showing results. **Rule: never use `?N` parameter syntax with better-sqlite3 — always plain `?`.**

### Deploy pitfalls (learned the hard way):

1. **`SNAP_PUBLIC_BASE_URL` must be set on the snap server.** Without it, the server defaults to `http://localhost:${PORT}` and both the `Link` header and `og:url` point to localhost. Farcaster's crawler hits the URL with a browser-like request first — if the HTML fallback's `Link` header doesn't contain the public URL, the crawler can't discover the snap JSON and shows a regular link embed instead of an interactive frame. Fix: set `SNAP_PUBLIC_BASE_URL=https://snap.mxjxn.com` in `/root/snap-projects/snap-server/.env` (or PM2 environment). Verify with `curl -sD - -o /dev/null https://snap.mxjxn.com/<id>` and check that the `Link` header contains the public URL, not localhost.
2. **Always verify after deploying** — curl the snap URL with the Accept header to confirm it serves valid JSON.
3. **Snap IDs are used directly as URL paths** — `https://snap.mxjxn.com/<id>`. Keep IDs short and descriptive (e.g. `eth-poll-q3m7`).
4. **`POST /api/snaps` upserts** — sending the same `id` again overwrites the snap. Use this for updates.
5. **Cannot test POST (button taps) locally** without setting `SKIP_JFS_VERIFICATION=true`. Production requires real JFS signatures from the Farcaster client.
6. **The HTML fallback auto-generates OG tags** from the snap JSON — no manual meta tag setup needed.

### SnapContext pitfalls:

- **`ctx.fid` does NOT exist**. `SnapContext` only has `action` and `request`. The FID is at `ctx.action.fid` (only present on POST actions, not GET).
- **`toggle_group` is a passive form field — it does NOT trigger POSTs**. It collects an input value client-side, but without a `button` with `action: "submit"`, the value never reaches the server. Always pair a `toggle_group` (or any input component) with a submit button.
- **`toggle_group` `options` MUST be a `string[]` — NOT `{label, value}` objects.** The spec defines options as a plain string array: `["Yes", "No", "Maybe"]`. Using objects like `{"label": "Yes", "value": "yes"}` causes the toggle_group to silently fail to render — no radio buttons appear at all. The user sees nothing to select.
- **`submit` action MUST include `params.target`** — without it, the client POSTs but does NOT collect form field values (`inputs` will be empty `{}`). The target URL tells the client where to POST and triggers input collection. If you omit `params.target`, toggle_group/input/slider values are silently lost. Example:
  ```json
  "on": { "press": { "action": "submit", "params": { "target": "https://snap.mxjxn.com/my-poll" } } }
  ```
- **`button_index` is global across ALL buttons on the page**, not scoped to submit buttons. If you have 3 compose_cast buttons then 2 nav buttons, the nav "Back" button is index 3 and "Next" is index 4 — not 0 and 1. Do NOT rely on `button_index` for navigation logic.
- **`createInMemoryDataStore()` does NOT persist on serverless** (Vercel Edge functions). Each cold start gets a fresh store. For persistent storage, use `createTursoDataStore` (see Persistent Storage section above).
- **Stateless navigation pattern**: For multi-page snaps, encode the target page in the submit button's `target` URL as a query param. The Farcaster client POSTs to that URL, and the server reads the param from `ctx.request.url`:
  ```ts
  // In snap handler:
  const url = new URL(ctx.request.url);
  const page = parseInt(url.searchParams.get("p") || "1", 10);

  // In button definition:
  { type: "button", props: { label: "Next →" },
    on: { press: { action: "submit", params: { target: `${baseUrl}?p=${page + 1}` } } } }
  ```
  This avoids needing server-side state entirely and works reliably.

### Credentials

- **`NEYNAR_API_KEY`** + **`NEYNAR_SIGNER_UUID`** — used by `fc_cast.sh` for casting on Farcaster. These are project-specific: mxjxn's personal signer ≠ suchbot's signer. Always verify the `author_fid` in the cast response matches the intended account (4905 = mxjxn, 874249 = suchbot).

### Posting snap URLs on Farcaster:

Use `fc_cast.sh` with `--embed` — never raw curl. One cast, one embed. See the `farcaster-skill` for details.

**Snap embeds DO work in reply casts.** The "replies can't have embeds" claim is a myth (debunked April 2026). If a snap doesn't render in a reply, the cause is JSON validation — not the cast type. Mobile rendering may be unreliable (possible Farcaster client bug).

**Cast about the CONTENT, not the implementation.** Users don't care about badges, text sizing, separators, or layout. Write about what the snap does and why someone should try it. Implementation details are for developers, not for Farcaster.

## Step 6: Verify ALL pages before casting

**MANDATORY: Validate every page in the emulator before casting.** Do NOT cast until all pages render correctly. Skipping this step causes public failures — the user sees broken snaps.

For multi-page snaps, test each page URL individually:
1. Open `https://farcaster.xyz/~/developers/snaps` (requires Farcaster login)
2. Paste each snap URL one at a time (e.g. `https://snap.mxjxn.com/tour-0`, `tour-1`, etc.)
3. Verify it renders correctly (no "Invalid snap" error, no blank frame)
4. Test navigation buttons work (tap Next/Back and confirm page transitions)

Also sanity-check via curl:

```bash
curl -fsSL -H 'Accept: application/vnd.farcaster.snap+json' 'https://snap.mxjxn.com/<id>'
```

Expect **HTTP 200** and valid snap JSON with content type `application/vnd.farcaster.snap+json`.

## Step 7: User output

Tell the user:

- The live URL: **`https://snap.mxjxn.com/<id>`**
- Short note on what the snap does (elements, buttons, interactive behavior)

---

## Mini Apps SDK Reference

For building full Farcaster Mini Apps (not snaps), see `references/miniapps-sdk-reference.md` — extracted from the official docs at miniapps.farcaster.xyz. Covers:

- SDK API (ready, context, signIn, composeCast, openUrl, openMiniApp, addMiniApp, viewCast, viewProfile, viewToken, sendToken, swapToken, close, haptics, isInMiniApp, requestCameraAndMicrophoneAccess, signManifest)
- Context API properties (fid, user, client, channel, cast, etc.)
- Manifest specification
- Mini App embed spec
- Quick Auth flow
- Ethereum & Solana wallet interaction
- Notification sending
- Publishing and discovery
- Back navigation, universal links, app surface sizing

The raw 173KB doc dump is at `references/miniapps-llms-full-raw.txt` for deep reference.

## Neynar API

For Farcaster REST API operations (casting, feeds, user lookup, channels, search), see the `farcaster-skill` which covers Neynar v2 via bash scripts.
