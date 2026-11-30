# 06 Community triage and reply assistant

**Pillar:** Community management  
**Funnel stage:** Retention  
**Runs on:** Webhook (your bot)

Sorts every Telegram or Discord message, drafts a reply from your FAQ and pings mods on scams and urgent issues.

## The problem
Busy community channels bury real support issues, and scammers move fast. Mods end up answering the same five questions while risky messages slip past.

## How it works
```mermaid
flowchart LR
  n0(["Incoming message"])
  n1["Settings"]
  n2["Build request"]
  n3{{"Ask Claude"}}
  n4["Read AI reply"]
  n5["Safety rules"]
  n6["Reply to the bot"]
  n7{"Needs a human?"}
  n8["Format mod alert"]
  n9["Alert moderators"]
  n10["Prepare log row"]
  n11["Log to Google Sheet"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n5 --> n7
  n5 --> n10
  n7 -- yes --> n8
  n8 --> n9
  n10 --> n11
```

1. Your bot sends each new message to the webhook (sample message pinned for testing).
2. Claude labels the category, sentiment and urgency, then drafts a reply using only your FAQ.
3. Hard-coded safety rules run after the AI and catch recovery phrase, private key and fake support patterns.
4. The bot gets the suggested reply back right away, so it can post it or hand it to a mod.
5. Urgent or risky messages trigger a mod alert. Every message is logged to Google Sheets.

## What you need
- n8n (cloud or self-hosted)
- An Anthropic API key for the Claude calls
- A Google Sheet with these tabs:
  - `Community log` (output): [community-log.csv](../../templates/community-log.csv)
- A Slack or Discord incoming webhook URL for the alerts
- A Telegram or Discord bot (or any tool) that can POST each new message to the webhook

## Settings to edit
Everything you might want to change lives in the **Settings** node at the start of the workflow:

- `faq`: your real questions and answers
- `official_links`
- `reply_style`
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` if you want a different Claude model

## Test it with a real request
A sample message is pinned to the webhook node, so **Test workflow** works right away. To send your own, copy the test URL from the **Incoming message** node and run:

```bash
curl -X POST 'YOUR_TEST_WEBHOOK_URL' \
  -H 'Content-Type: application/json' \
  -d '{"platform":"Discord","username":"sam","channel":"support","message":"My transaction has been pending for 2 hours","message_link":""}'
```

The response is the triage result with a suggested reply your bot can post or hand to a mod.

## What to measure
- First response time
- Share of messages answered from the FAQ
- Scam messages caught before a user reports losing funds

## From my work
Community work has been part of every role I've had in Web3, including crisis comms when a product winds down.

## Built with
n8n Webhook, Claude API, JavaScript safety rules, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps for every workflow are in [SETUP.md](../../SETUP.md).
