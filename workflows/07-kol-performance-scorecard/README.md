# 07 KOL performance scorecard

**Pillar:** Influencer and KOL marketing  
**Funnel stage:** Awareness and acquisition  
**Runs on:** Every Monday 10am

Weekly KOL leaderboard with CPM, cost per engagement and cost per signup, sorted into keep, renegotiate or drop.

## The problem
KOL budgets get renewed on gut feel and follower counts. Without cost per result, the same expensive posts get booked again.

## How it works
```mermaid
flowchart LR
  n0(["Test run"])
  n1(["Every Monday 10am"])
  n2["Settings"]
  n3["Read KOL tracker"]
  n4["Score each KOL"]
  n5["Build summary request"]
  n6{{"Ask Claude"}}
  n7["Read AI reply"]
  n8["Format scorecard"]
  n9["Send to Slack or Discord"]
  n10["Save to KOL scorecard"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n4 --> n10
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
```

1. Runs every Monday and reads the KOL tracker sheet (sample rows pinned for testing).
2. Code calculates CPM, cost per engagement, engagement rate, click rate and cost per signup for each post.
3. Each KOL gets a 0 to 100 score against your targets and a tier. Rows missing data are marked Needs data.
4. Claude writes the summary: top performers, underperformers with an action, and where to shift budget.
5. The leaderboard goes to Slack or Discord and the scores are saved to a KOL scorecard tab.

## What you need
- n8n (cloud or self-hosted)
- An Anthropic API key for the Claude calls
- A Google Sheet with these tabs:
  - `KOL tracker` (input): [kol-tracker.csv](../../templates/kol-tracker.csv)
  - `KOL scorecard` (output): [kol-scorecard.csv](../../templates/kol-scorecard.csv)
- A Slack or Discord incoming webhook URL for the alerts

## Settings to edit
Everything you might want to change lives in the **Settings** node at the start of the workflow:

- `targets`: your CPM, cost per engagement, cost per signup, engagement rate and click rate goals
- `currency`
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` if you want a different Claude model

## What to measure
- Cost per signup across the KOL program
- Budget moved from Drop tier to Keep and scale tier
- Hours spent on KOL reporting each week

## From my work
I've handled 200+ global and local KOLs in fintech and tradfi and tracked KOL performance.

## Built with
n8n, Google Sheets, JavaScript scoring, Claude API, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps for every workflow are in [SETUP.md](../../SETUP.md).
