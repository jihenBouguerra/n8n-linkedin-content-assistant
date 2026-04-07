# LinkedIn Content Assistant (n8n)

This repository contains one n8n workflow export: `code.json`.

The workflow reads OpenAI news, summarizes the top stories, generates three LinkedIn draft styles per story, then provides a one-click copy/open page for posting.

## Workflow Name

- `OpenAI News - One-Click Minimalist (Final)`

## What Is In `code.json`

Three connected flows:

1. Morning Brief
2. Topic-to-Drafts Ghostwriting
3. Draft-to-LinkedIn Posting Page

## Flow 1: Morning Brief

Nodes used:

- `When clicking 'Execute workflow'`
- `Seed URLs`
- `Split Out`
- `HTTP Request`
- `Combine Text`
- `AI Agent - Summarize`
- `Build Topics Email`
- `Send Topics Email`

Behavior:

- `Seed URLs` returns `https://openai.com/news/rss.xml`.
- `Combine Text` parses RSS items and builds a plain-text digest.
- Digest is trimmed to 12,000 characters.
- `AI Agent - Summarize` uses `gpt-4o-mini` and strict structured output.
- Output format: 5 topics with `id`, `title`, `summary`, `link`.
- `Build Topics Email` creates a styled HTML email.
- Each topic card includes:
   - Article link (`Read full article ->`)
   - Action link (`Write Posts About This ->`)

Important current detail from code:

- The action link is hardcoded to `webhook-test`:
   - `https://jihenbg.app.n8n.cloud/webhook-test/a05d4473-3d4a-40f8-9e76-08ccb00dd431`

## Flow 2: Topic-to-Drafts Ghostwriting

Nodes used:

- `Webhook` (path: `a05d4473-3d4a-40f8-9e76-08ccb00dd431`)
- `HTTP Request - Fetch Article`
- `Extract Article Text`
- `AI Agent - Ghostwriter`
- `Build Final Drafts Email`
- `Send Final Drafts Email`

Behavior:

- Webhook receives `title`, `summary`, `link` through query params.
- Article fetch uses `continueOnFail: true`.
- `Extract Article Text` strips script/style/html, normalizes whitespace, and trims to 6,000 chars.
- If article extraction fails or is too short, summary text is used as fallback context.
- `AI Agent - Ghostwriter` uses `gpt-4o-mini` and returns exactly 3 drafts:
   - The Sarcastic Realist
   - The Hype Kid
   - The Storyteller
- Each draft includes generated hashtags.
- Draft email includes `Use This Draft ->` links with combined `content + hashtags`.

Important current detail from code:

- Draft action links are hardcoded to `webhook-test`:
   - `https://jihenbg.app.n8n.cloud/webhook-test/post-to-linkedin`

## Flow 3: Draft-to-LinkedIn Posting Page

Nodes used:

- `Webhook - Post to LinkedIn` (path: `post-to-linkedin`, response mode: `responseNode`)
- `Post to LinkedIn`
- `Build LinkedIn Page`
- `Respond to Webhook`

Behavior:

- Receives final post text in `query.content`.
- Builds an HTML page with a textarea preview and a `Copy & Open LinkedIn ->` button.
- Button action in browser:
1. Opens `https://www.linkedin.com/feed/?shareActive=true`
2. Copies text to clipboard
3. Falls back to text selection if clipboard fails
- HTML response is returned via `Respond to Webhook` as `text/html; charset=utf-8`.

## Models, Credentials, and Current Defaults

- LLM nodes: `OpenAI Chat Model` and `OpenAI Chat Model1`
- Model: `gpt-4o-mini` on both agents
- Gmail destination currently set to: `boujihen647@gmail.com`
- LinkedIn OAuth credential node present: `Post to LinkedIn`

## Import and Run

1. Import `code.json` into n8n.
2. Reconnect OpenAI, Gmail, and LinkedIn credentials in your instance.
3. Replace hardcoded webhook domain URLs in code nodes if you are not using `jihenbg.app.n8n.cloud`.
4. Replace `webhook-test` URLs with production `webhook` URLs for real usage.
5. Run the workflow and trigger Flow 1 from manual execution.

## Note About `webhook-test`

`webhook-test` URLs only work during testing in n8n editor mode. For production behavior, use the production webhook endpoints (`/webhook/...`) and update the hardcoded links in the code nodes.
