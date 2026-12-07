# 06 Community triage and reply assistant

**Pillar:** Community management  
**Funnel stage:** Retention  
**Runs:** Webhook from a Telegram or Discord bot

It sorts every community message, drafts a reply from the FAQ and alerts mods to scams and urgent issues.

## Why I built it
In busy Web3 channels, real support issues get buried and scammers move fast. Mods end up answering the same five questions while risky messages slip past. I wanted the repeat questions handled and the dangerous ones flagged right away.

## How it works
```mermaid
flowchart LR
  n0(["Incoming message"])
  n1["Settings"]
  n2["Build request"]
  n3{{"Ask AI"}}
  n4["Read AI reply"]
  n5["Safety rules"]
  n6["Reply to the bot"]
  n7{"Needs a human?"}
  n8["Format mod alert"]
  n9["Alert moderators"]
  n10["Prepare log row"]
  n11["Log to Google Sheet"]
  n12["Shared settings"]
  n0 --> n12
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
  n12 --> n1
```

1. The bot sends each new message to the webhook. A sample message is pinned for testing.
2. The AI step labels the category, sentiment and urgency, then drafts a reply using only the FAQ.
3. Hard-coded safety rules run after the AI and catch recovery phrase, private key and fake support patterns.
4. The bot gets the suggested reply back right away, so it can post it or hand it to a mod.
5. Urgent or risky messages trigger a mod alert. Every message is logged to Google Sheets.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key
- A Google Sheet with a `Community log` tab ([community-log.csv](../../templates/community-log.csv))
- [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify) imported first, with your sheet link and Slack or Discord webhook in them
- A Telegram or Discord bot (or any tool) that can POST each new message to the webhook

## Making it yours
All settings live in the **Settings** node at the start:

- `faq`: your real questions and answers
- `official_links`
- `reply_style`

## Testing with a real request
A sample message is pinned to the webhook node, so **Test workflow** works right away. To send your own, copy the test URL from the **Incoming message** node and run:

```bash
curl -X POST 'YOUR_TEST_WEBHOOK_URL' \
  -H 'Content-Type: application/json' \
  -d '{"platform":"Discord","username":"sam","channel":"support","message":"My transaction has been pending for 2 hours","message_link":""}'
```

The response is the triage result, with a suggested reply the bot can post or hand to a mod.

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- First response time
- Share of messages answered from the FAQ
- Scam messages caught before a user reports losing funds

## Where it comes from
Community has been part of every role I've had in Web3, including crisis comms when a product winds down.

## Built with
n8n Webhook, Claude API, JavaScript safety rules, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
