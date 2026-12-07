# 02 Campaign brief generator

**Pillar:** Strategy and planning  
**Funnel stage:** Ops layer  
**Runs:** Form

A short form goes in and a full-funnel campaign brief comes out, with KPIs, a channel plan, a timeline and a budget split.

## Why I built it
When timelines get tight, the brief is the first thing to go. I've seen campaigns launch with no written KPIs and no plan past the first post. I wanted writing a solid brief to take five minutes, so there's no reason to skip it.

## How it works
```mermaid
flowchart LR
  n0(["Campaign brief form"])
  n1["Settings"]
  n2["Build request"]
  n3{{"Ask AI"}}
  n4["Read AI reply"]
  n5["Render brief"]
  n6["Format message"]
  n7["Send to Slack or Discord"]
  n8["Log to Google Sheet"]
  n9["Shared settings"]
  n0 --> n9
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n5 --> n8
  n6 --> n7
  n9 --> n1
```

1. Someone fills in the form: product, goal, audience, markets, budget, timeline and constraints.
2. The AI step writes a brief covering awareness, consideration, conversion and retention, using only the channels the team can actually run.
3. Anything the form didn't cover is listed as an assumption, so nobody mistakes a guess for a fact.
4. The brief is posted to Slack or Discord as readable Markdown and saved to Google Sheets.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key
- A Google Sheet with a `Briefs` tab ([briefs.csv](../../templates/briefs.csv))
- [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify) imported first, with your sheet link and Slack or Discord webhook in them

## Making it yours
All settings live in the **Settings** node at the start:

- `channels_available`: the channels your team can actually run
- `brand_voice`

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- Time from request to approved brief
- Share of campaigns launched with written KPIs
- Revision rounds per brief

## Where it comes from
I've run social and community campaigns end to end at every company I've worked at: product launches, seasonal pushes, growth and evergreen. This is the brief structure I kept coming back to.

## Built with
n8n Forms, Claude API, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
