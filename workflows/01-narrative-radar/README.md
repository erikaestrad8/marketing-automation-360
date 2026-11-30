# 01 Narrative radar

**Pillar:** Research and insights  
**Funnel stage:** Ops layer  
**Runs on:** Every Monday 9am

A weekly brief on what moved in your market, with content angles the team can post the same day.

## The problem
Social teams lose hours every week scrolling news sites and X to figure out what to talk about. Most of it never turns into content.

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
  n7{{"Ask Claude"}}
  n8["Read AI reply"]
  n9["Format digest"]
  n10["Send to Slack or Discord"]
  n11["Prepare sheet row"]
  n12["Log to Google Sheet"]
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
  n9 --> n10
  n11 --> n12
```

1. Runs every Monday at 9am (or on demand).
2. Reads your industry RSS feeds plus a Google News search for each keyword and competitor.
3. Keeps only the last 7 days, removes duplicates and caps the list at 40 stories.
4. Claude writes the brief: summary, themes with evidence links, competitor moves, risks and 4 to 6 content angles with hooks.
5. Posts the brief to Slack or Discord and logs it to a Google Sheet so you can look back at past weeks.

## What you need
- n8n (cloud or self-hosted)
- An Anthropic API key for the Claude calls
- A Google Sheet with these tabs:
  - `Radar` (output): [radar.csv](../../templates/radar.csv)
- A Slack or Discord incoming webhook URL for the alerts

## Settings to edit
Everything you might want to change lives in the **Settings** node at the start of the workflow:

- `feeds`: RSS links for your industry
- `keywords` and `competitors`: each becomes a Google News search
- `brand_context`: one line about who the brief is for
- `lookback_days` and `max_articles`
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` if you want a different Claude model

## What to measure
- Time spent on weekly news research before and after
- Share of weekly posts that came from a radar angle
- Reaction time on big industry news (hours from story to post)

## Built with
n8n, RSS, Google News, Claude API, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps for every workflow are in [SETUP.md](../../SETUP.md).
