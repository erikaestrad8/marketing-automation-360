# 07 KOL performance scorecard

**Pillar:** Influencer and KOL marketing  
**Funnel stage:** Awareness and acquisition  
**Runs:** Every Monday 10am

A weekly KOL leaderboard with CPM, cost per engagement and cost per signup, sorting every creator into keep, renegotiate or drop.

## Why I built it
KOL budgets often get renewed on gut feel and follower counts. Without cost per result, the same expensive posts get booked again. After managing 200+ KOLs, I wanted the numbers in front of the team every Monday before anyone rebooks.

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

1. Every Monday it reads the KOL tracker sheet. Sample rows are pinned for testing.
2. Code works out CPM, cost per engagement, engagement rate, click rate and cost per signup for each post.
3. Each KOL gets a score from 0 to 100 against my targets, plus a tier. Rows missing data are marked Needs data.
4. The AI step writes the summary: top performers, underperformers with a next action, and where to move budget.
5. The leaderboard goes to Slack or Discord and the scores are saved to a KOL scorecard tab.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key
- A Google Sheet with these tabs:
  - `KOL tracker` (input): [kol-tracker.csv](../../templates/kol-tracker.csv)
  - `KOL scorecard` (output): [kol-scorecard.csv](../../templates/kol-scorecard.csv)
- A Slack or Discord incoming webhook

## Making it yours
All settings live in the **Settings** node at the start:

- `targets`: CPM, cost per engagement, cost per signup, engagement rate and click rate goals
- `currency`
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` to switch models

## How I measure it
- Cost per signup across the KOL program
- Budget moved from the Drop tier to the Keep and scale tier
- Hours spent on KOL reporting each week

## Where it comes from
I've handled 200+ global and local KOLs in fintech and tradfi and tracked their performance.

## Built with
n8n, Google Sheets, JavaScript scoring, Claude API, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
