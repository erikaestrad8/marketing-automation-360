# 02 Campaign brief generator

**Pillar:** Strategy and planning  
**Funnel stage:** Ops layer  
**Runs on:** Form

A short form in, a full-funnel campaign brief out, with KPIs, channel plan, timeline and budget split.

## The problem
Briefs get skipped when timelines are tight, so campaigns launch without clear KPIs or a plan for every stage of the funnel.

## How it works
```mermaid
flowchart LR
  n0(["Campaign brief form"])
  n1["Settings"]
  n2["Build request"]
  n3{{"Ask Claude"}}
  n4["Read AI reply"]
  n5["Render brief"]
  n6["Format message"]
  n7["Send to Slack or Discord"]
  n8["Log to Google Sheet"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n5 --> n8
  n6 --> n7
```

1. Someone fills in the n8n form: product, goal, audience, markets, budget, timeline and constraints.
2. Claude writes a brief that covers awareness, consideration, conversion and retention, using only channels you allow.
3. Anything missing is listed as an assumption, so nobody mistakes a guess for a fact.
4. The brief is posted to Slack or Discord as readable Markdown and saved to Google Sheets.

## What you need
- n8n (cloud or self-hosted)
- An Anthropic API key for the Claude calls
- A Google Sheet with these tabs:
  - `Briefs` (output): [briefs.csv](../../templates/briefs.csv)
- A Slack or Discord incoming webhook URL for the alerts

## Settings to edit
Everything you might want to change lives in the **Settings** node at the start of the workflow:

- `channels_available`: the channels your team can actually run
- `brand_voice` and `house_rules`
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` if you want a different Claude model

## What to measure
- Time from request to approved brief
- Share of campaigns launched with written KPIs
- Number of revision rounds per brief

## From my work
I've run social and community campaigns end to end at every company I've worked at: product launches, seasonal pushes, growth and evergreen.

## Built with
n8n Forms, Claude API, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps for every workflow are in [SETUP.md](../../SETUP.md).
