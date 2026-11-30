# 10 Ad fatigue watchdog and copy refresh

**Pillar:** Paid media  
**Funnel stage:** Acquisition and conversion  
**Runs on:** Every day 8am

Spots ads with falling click rate or rising cost per conversion and writes three fresh variants for each one.

## The problem
Ad fatigue shows up slowly. By the time someone notices in the ads manager, the budget has been spent on tired creative for a week.

## How it works
```mermaid
flowchart LR
  n0(["Test run"])
  n1(["Every day 8am"])
  n2["Settings"]
  n3["Read ad performance"]
  n4["Find tired ads"]
  n5["Build request"]
  n6{{"Ask Claude"}}
  n7["Read AI reply"]
  n8["Format alert"]
  n9["Send to Slack or Discord"]
  n10["Prepare refresh row"]
  n11["Save to Ad refresh"]
  n0 --> n2
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n7 --> n10
  n8 --> n9
  n10 --> n11
```

1. Runs every morning and reads daily ad results from a sheet (any ads platform export works).
2. For each ad, code compares the last 3 days with the 7 days before.
3. Ads are flagged for a click rate drop, a click rate under your floor, or cost per conversion over your limit.
4. For each flagged ad, Claude writes a short diagnosis, three variants on different angles and a test plan.
5. Alerts go to Slack or Discord and the variants are saved to an Ad refresh tab.

## What you need
- n8n (cloud or self-hosted)
- An Anthropic API key for the Claude calls
- A Google Sheet with these tabs:
  - `Ad performance` (input): [ad-performance.csv](../../templates/ad-performance.csv)
  - `Ad refresh` (output): [ad-refresh.csv](../../templates/ad-refresh.csv)
- A Slack or Discord incoming webhook URL for the alerts

## Settings to edit
Everything you might want to change lives in the **Settings** node at the start of the workflow:

- `thresholds`: fatigue drop, click rate floor, max cost per conversion, minimum impressions
- `brand_voice` and `house_rules`
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` if you want a different Claude model

## What to measure
- Days from fatigue starting to new creative live
- Click rate recovery after refresh
- Spend on flagged ads

## Built with
n8n, Google Sheets, JavaScript analysis, Claude API, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps for every workflow are in [SETUP.md](../../SETUP.md).
