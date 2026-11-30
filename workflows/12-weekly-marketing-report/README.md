# 12 Weekly marketing report

**Pillar:** Analytics and reporting  
**Funnel stage:** Ops layer  
**Runs on:** Every Monday 8am

Week-over-week change for every channel and metric, written up as a report with wins, concerns and next steps.

## The problem
Weekly reports eat a morning of copying numbers between dashboards, and the write-up still ends up as a list of numbers with no next steps.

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

1. Runs every Monday and reads a simple KPI log (week, channel, metric, value). Other workflows or a quick manual update can fill it.
2. Code finds the two latest weeks and works out the change for every metric. Big moves are flagged.
3. Claude writes the report: headline, summary, wins, concerns, likely drivers and actions with owners.
4. The report goes to Slack or Discord and a Reports tab keeps the history.

## What you need
- n8n (cloud or self-hosted)
- An Anthropic API key for the Claude calls
- A Google Sheet with these tabs:
  - `KPI log` (input): [kpi-log.csv](../../templates/kpi-log.csv)
  - `Reports` (output): [reports.csv](../../templates/reports.csv)
- A Slack or Discord incoming webhook URL for the alerts

## Settings to edit
Everything you might want to change lives in the **Settings** node at the start of the workflow:

- `report_for`, `north_star` and `big_move` threshold
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` if you want a different Claude model

## What to measure
- Hours spent on the weekly report
- Share of report actions completed the following week

## Built with
n8n, Google Sheets, JavaScript analysis, Claude API, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps for every workflow are in [SETUP.md](../../SETUP.md).
