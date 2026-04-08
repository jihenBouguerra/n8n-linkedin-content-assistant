# LinkedIn Content Assistant

This project helps you create LinkedIn posts from AI news with very little manual work.

You only need one file from this folder: `code.json`.

After setup, your daily flow is simple:

1. Get an email with 5 news topics.
2. Click one topic.
3. Receive 5 ready-to-use post drafts.
4. Click once to copy and open LinkedIn.

## Who This Is For

This guide is written for non-technical users.

You do not need coding knowledge. You only need:

- An n8n account
- An OpenAI account/API key
- A Gmail account (to receive emails)
- A LinkedIn account

## What Is In This Project

- `code.json`: the full workflow export to import into n8n
- `description.txt`: additional notes for your AI writing workflow

## Workflow Screenshot (n8n)

![n8n workflow overview](docs/n8n-workflow.png)

This image shows the full workflow in 3 connected parts:

1. Top row: collects AI news and sends the first topics email.
2. Middle row: when you click a topic, it generates post drafts and emails them to you.
3. Bottom row: opens a page to copy your selected draft and post it on LinkedIn.

To show the screenshot in this README, save your image file at:

- `docs/n8n-workflow.png`

## 5-Minute Setup

1. Open n8n.
2. Import `code.json`.
3. Reconnect credentials when n8n asks:
  - OpenAI
  - Gmail
  - LinkedIn
4. Save the workflow.
5. Run once manually to test.

If you are not using your own n8n domain, update the hardcoded links in the two email-building code nodes.

Use your domain format like this:

- `your-subdomain.app.n8n.cloud`

## What Happens When You Run It

The workflow has 3 parts.

### 1) Morning Topics Email

- It reads AI news from multiple sources.
- It picks the best 5 topics.
- It sends you an email with clickable topic cards.

### 2) Draft Generation

When you click a topic in the email:

- It generates 5 draft posts in different styles.
- It sends you another email with these drafts.
- Each draft has a `Use This Draft` button.

### 3) Post to LinkedIn Page

When you click `Use This Draft`:

- A page opens with your selected text.
- One button copies the text and opens LinkedIn posting.

## How To Personalize It (No Code Skills)

Use this checklist to make it feel like your own assistant.

1. Change where emails go:
  - In n8n, open the Gmail send nodes.
  - Replace the current destination with your email address.

2. Change writing tone:
  - Open the node named `AI Agent - Ghostwriter`.
  - Edit the prompt text in plain language.
  - Example: "Write in a professional and calm tone, less playful, no slang."

3. Change post length:
  - In the same ghostwriter prompt, ask for shorter or longer posts.
  - Example: "Each draft should be 5-7 lines."

4. Change hashtags style:
  - In the prompt, add your rule.
  - Example: "Use at most 3 hashtags, all business-focused."

5. Change news sources (optional):
  - Open the `Seed URLs` node.
  - Replace or add RSS links you trust.

## How To Personalize News Sources

You can control where the news comes from by editing the `Seed URLs` node.

1. Open the `Seed URLs` node in n8n.
2. Keep a balanced mix of source types:
  - Official AI company blogs
  - Tech journalism sites
  - Relevant Reddit communities
3. Remove sources you do not trust.
4. Add sources that match your niche (for example: AI for marketing, AI for coding, or AI policy).
5. Test the workflow and check if the topics are relevant.

Tip: Add only 1-2 new sources at a time, then test again.

## Safe Beginner Rules

- Change one thing at a time.
- Run a test after every change.
- Keep a backup copy of the workflow before big edits.
- If an email link does not work, check whether it still uses `/webhook-test/`.

## Test vs Real Use

- `/webhook-test/` links work only while testing in the n8n editor.
- For real daily use, replace them with `/webhook/` links.

## Current Defaults In This Workflow

- Model used: `gpt-4o-mini`
- Gmail destination: set this to your own email address
- Webhook domain: set this to your own n8n domain (example: `your-subdomain.app.n8n.cloud`)

## Quick Daily Routine

1. Run the workflow (or schedule it in n8n).
2. Open the topics email.
3. Click your favorite topic.
4. Pick one draft from the drafts email.
5. Click to copy and publish on LinkedIn.

You are done.
