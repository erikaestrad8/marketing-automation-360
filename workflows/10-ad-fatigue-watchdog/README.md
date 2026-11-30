# 10 Ad fatigue watchdog and copy refresh

**Pillar:** Paid media  
**Funnel stage:** Acquisition and conversion  
**Runs:** Every day 8am

It spots ads with a falling click rate or a rising cost per conversion, and writes three fresh variants for each one.

## Why I built it
Ad fatigue creeps in slowly. By the time someone notices in the ads manager, a week of budget has gone to tired creative. I wanted a daily check that catches it early and arrives with replacement copy ready to test.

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

1. Every morning it reads daily ad results from a sheet. Any ads platform export works.
2. For each ad, code compares the last 3 days with the 7 days before.
3. Ads are flagged for a click rate drop, a click rate under the floor, or cost per conversion over the limit.
4. For each flagged ad, the AI step writes a short diagnosis, three variants on different angles and a test plan.
5. Alerts go to Slack or Discord and the variants are saved to an Ad refresh tab.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key
- A Google Sheet with these tabs:
  - `Ad performance` (input): [ad-performance.csv](../../templates/ad-performance.csv)
  - `Ad refresh` (output): [ad-refresh.csv](../../templates/ad-refresh.csv)
- A Slack or Discord incoming webhook

## Making it yours
All settings live in the **Settings** node at the start:

- `thresholds`: fatigue drop, click rate floor, max cost per conversion, minimum impressions
- `brand_voice` and `house_rules`
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` to switch models

## How I measure it
- Days from fatigue starting to new creative going live
- Click rate recovery after a refresh
- Spend on flagged ads

## Built with
n8n, Google Sheets, JavaScript analysis, Claude API, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
