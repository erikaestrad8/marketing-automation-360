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
  n0(["Every day 8am"])
  n1["Settings"]
  n2["Read ad performance"]
  n3["Find tired ads"]
  n4["Build request"]
  n5{{"Ask AI"}}
  n6["Read AI reply"]
  n7["Format alert"]
  n8["Send to Slack or Discord"]
  n9["Prepare refresh row"]
  n10["Save to Ad refresh"]
  n11["Shared settings"]
  n0 --> n11
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n6 --> n9
  n7 --> n8
  n9 --> n10
  n11 --> n1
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
- [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify) imported first, with your sheet link and Slack or Discord webhook in them

## Making it yours
All settings live in the **Settings** node at the start:

- `thresholds`: fatigue drop, click rate floor, max cost per conversion, minimum impressions
- `brand_voice`

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- Days from fatigue starting to new creative going live
- Click rate recovery after a refresh
- Spend on flagged ads

## Built with
n8n, Google Sheets, JavaScript analysis, Claude API, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
