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
  n0(["Test run"])
  n1(["Every Monday 8am"])
  n2["Settings"]
  n3["Read KPI log"]
  n4["Week over week"]
  n5["Build request"]
  n6{{"Ask Claude"}}
  n7["Read AI reply"]
  n8["Format report"]
  n9["Send to Slack or Discord"]
  n10["Prepare report row"]
  n11["Save to Reports"]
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
- A Slack or Discord incoming webhook

## Making it yours
All settings live in the **Settings** node at the start:

- `report_for`, `north_star` and the `big_move` threshold
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` to switch models

## How I measure it
- Hours spent on the weekly report
- Share of report actions completed the following week

## Built with
n8n, Google Sheets, JavaScript analysis, Claude API, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
