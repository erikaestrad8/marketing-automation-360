# 01 Narrative radar

**Pillar:** Research and insights  
**Funnel stage:** Ops layer  
**Runs:** Every Monday 9am

Every Monday morning I get a brief on what moved in the market that week, with content angles the team can post the same day.

## Why I built it
On every social team I've been on, someone loses hours each week scrolling news sites and X to work out what to talk about. Most of that reading never turns into a post. I wanted the research done before the week starts, so the team spends its time writing.

## How it works
```mermaid
flowchart LR
  n0(["Test run"])
  n1(["Every Monday 9am"])
  n2["Settings"]
  n3["Build feed list"]
  n4["Read feeds"]
  n5["Clean and dedupe"]
  n6["Build request"]
  n7{{"Ask AI"}}
  n8["Read AI reply"]
  n9["Format digest"]
  n10["Send to Slack or Discord"]
  n11["Prepare sheet row"]
  n12["Log to Google Sheet"]
  n13["Prepare calendar briefs"]
  n14["Add briefs to calendar"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n8 --> n11
  n8 --> n13
  n9 --> n10
  n11 --> n12
  n13 --> n14
```

1. It runs every Monday at 9am, or whenever I trigger it by hand.
2. It reads my industry RSS feeds plus a Google News search for each keyword and competitor I track.
3. It keeps the last 7 days only, removes duplicates and caps the list at 40 stories.
4. The AI step turns those stories into a brief: a summary, themes with source links, competitor moves, risks and 4 to 6 content angles with hooks.
5. The brief lands in Slack or Discord and gets logged to a Google Sheet, so I can look back at past weeks.
6. The top 3 content angles become `Calendar` rows with status Brief, one a day from tomorrow, for an account in [workflow 04](../04-multi-account-content-calendar). 04 drafts them in that account's voice, I approve them, and [workflow 15](../15-approved-post-publisher) posts them.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key
- A Google Sheet with a `Radar` tab ([radar.csv](../../templates/radar.csv)) and the `Calendar` tab from workflow 04 ([calendar.csv](../../templates/calendar.csv))
- A Slack or Discord incoming webhook

## Making it yours
I put every setting in one **Settings** node at the start, so nothing is buried in the flow:

- `feeds`: RSS links for your industry
- `keywords` and `competitors`: each one becomes a Google News search
- `brand_context`: one line on who the brief is for
- `lookback_days` and `max_articles`
- `calendar_handoff`: on or off, which workflow 04 account the briefs go to, and how many angles to send
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` to switch models

## How I measure it
- Time spent on weekly news research, before and after
- Share of weekly posts that started from a radar angle
- Hours from a big industry story to our first post about it

## Built with
n8n, RSS, Google News, Claude API, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
