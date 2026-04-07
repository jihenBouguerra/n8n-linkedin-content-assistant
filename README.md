# LinkedIn Content Assistant — n8n Workflow

A personal LinkedIn content assistant built on [n8n](https://n8n.io). It scans OpenAI's news feed, picks the 5 most important stories, and uses a ghostwriter AI to turn them into ready-to-post LinkedIn drafts — with one-click posting.

---

## How It Works

Three independent flows run inside a single n8n workflow file (`code.json`):

```
Flow 1: Fetch RSS → Summarize with AI → Morning email (5 topic cards)
            ↓ (click a topic)
Flow 2: Fetch full article → Ghostwrite 3 drafts → Drafts email
            ↓ (click a draft)
Flow 3: Render posting page → Copy to clipboard + open LinkedIn
```

---

## Flow 1 — Morning Brief

| Step | Node | What it does |
|------|------|--------------|
| 1 | Seed URLs → HTTP Request | Fetches `openai.com/news/rss.xml` |
| 2 | Combine Text | Parses XML, strips HTML, truncates to 12 000 chars |
| 3 | AI Agent - Summarize | `gpt-4o-mini` extracts the 5 most important topics |
| 4 | Build Topics Email → Gmail | Sends styled email with **"Write Posts About This →"** buttons |

Each button encodes `title`, `summary`, and `link` as query params and triggers Flow 2 via webhook.

---

## Flow 2 — Ghostwriting

| Step | Node | What it does |
|------|------|--------------|
| 5 | Webhook | Receives topic from email button click |
| 6 | HTTP Request - Fetch Article | Downloads full article (fails gracefully) |
| 7 | Extract Article Text | Strips HTML, truncates to 6 000 chars, falls back to summary |
| 8 | AI Agent - Ghostwriter | Writes 3 LinkedIn drafts, one per persona |
| 9 | Build Final Drafts Email → Gmail | Sends drafts with **"Use This Draft →"** buttons |

### Ghostwriter Personas

| Persona | Style |
|---------|-------|
| The Sarcastic Realist | Dry, deadpan, sharp insight — 3–4 sentences |
| The Hype Kid | Over-excited, punchy, 1–2 emojis — 3–5 sentences |
| The Storyteller | Narrative, warm, relatable opening — 4–6 sentences |

Each draft includes 3–5 topic-specific hashtags.

---

## Flow 3 — One-Click Posting

| Step | Node | What it does |
|------|------|--------------|
| 10 | Webhook - Post to LinkedIn | Receives selected draft content |
| 11 | Build LinkedIn Page | Renders a minimal HTML page with the post in a textarea |
| 12 | Respond to Webhook | Serves the HTML page to the browser |

The **"Copy & Open LinkedIn →"** button:
1. Opens `linkedin.com/feed/?shareActive=true` in a new tab
2. Copies the post + hashtags to clipboard
3. Falls back to select-all if Clipboard API is unavailable

---

## Setup

### Prerequisites

- [n8n](https://n8n.io) instance (cloud or self-hosted)
- OpenAI API key (or n8n free credits)
- Gmail account with OAuth2 configured in n8n

### Import & Configure

1. Import `code.json` into your n8n instance via **Workflows → Import from file**
2. In the **Send Topics Email** and **Send Final Drafts Email** nodes, update the `sendTo` address to your own email
3. Reconnect credentials:
   - `OpenAI Chat Model` / `OpenAI Chat Model1` → your OpenAI credential
   - `Send Topics Email` / `Send Final Drafts Email` → your Gmail OAuth2 credential
4. Update the webhook base URL in **Build Topics Email** and **Build Final Drafts Email**:
   - Replace `https://jihenbg.app.n8n.cloud/webhook/` with your own n8n instance URL

### Webhook URLs (update after import)

| Flow | Path |
|------|------|
| Topic selection | `/webhook/a05d4473-3d4a-40f8-9e76-08ccb00dd431` |
| Post to LinkedIn | `/webhook/post-to-linkedin` |

> ⚠️ Use `/webhook/` (production) not `/webhook-test/` — test URLs only work while the workflow is open in the n8n editor.

---

## Technical Notes

- **LLM**: `gpt-4o-mini` — used for both summarization and ghostwriting
- **Context limits**: RSS feed capped at 12 000 chars; article text at 6 000 chars
- **No database** — fully stateless; each run is independent
- **LinkedIn has no pre-fill URL** — clipboard + open-composer is the best available approach
- `continueOnFail: true` on the article fetch node ensures the ghostwriter always runs even if the article is unreachable

---

## Possible Improvements

- Add more RSS sources (Anthropic, Google DeepMind, Hugging Face, etc.)
- Schedule Flow 1 with n8n's Schedule Trigger to run every morning automatically
- Store sent drafts in Airtable or Notion to avoid reposting the same story
- Add a "Regenerate" button to get fresh drafts without re-selecting the topic
- Extend to other platforms (Twitter/X, Bluesky) with platform-specific styles
