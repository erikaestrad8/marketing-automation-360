# 12 Weekly marketing report

**Pillar:** Analytics and reporting  
**Funnel stage:** Ops layer  
**Runs:** Every Monday 8am

It shows the week-over-week change for every channel and metric, written up as a report with wins, concerns and next steps.

## Why I built it
The weekly report used to eat a Monday morning of copying numbers between dashboards, and it still ended up as a list of numbers with no next steps. I wanted the math done automatically and the write-up focused on what to do next.

## How it works
```mermaid
flowchart LR
  n0(["Every Monday 8am"])
  n1["Settings"]
  n2["Read KPI log"]
  n3["Week over week"]
  n4["Build request"]
  n5{{"Ask AI"}}
  n6["Read AI reply"]
  n7["Format report"]
  n8["Send to Slack or Discord"]
  n9["Prepare report row"]
  n10["Save to Reports"]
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

1. Every Monday it reads a simple KPI log (week, channel, metric, value). The other workflows or a quick manual update can fill it.
2. Code finds the two latest weeks and works out the change for every metric. Big moves are flagged.
3. The AI step writes the report: headline, summary, wins, concerns, likely drivers and actions with owners.
4. The report goes to Slack or Discord, and a Reports tab keeps the history.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key
- A Google Sheet with these tabs:
  - `KPI log` (input): [kpi-log.csv](../../templates/kpi-log.csv)
  - `Reports` (output): [reports.csv](../../templates/reports.csv)
- [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify) imported first, with your sheet link and Slack or Discord webhook in them

## Making it yours
All settings live in the **Settings** node at the start:

- `report_for`, `north_star` and the `big_move` threshold

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- Hours spent on the weekly report
- Share of report actions completed the following week

## Built with
n8n, Google Sheets, JavaScript analysis, Claude API, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
