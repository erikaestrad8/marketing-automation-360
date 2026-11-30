# 09 Lead to personalized welcome email

**Pillar:** Email, CRM and lifecycle  
**Funnel stage:** Conversion and retention  
**Runs on:** Form or website signup

Every signup gets a segment, a lead score and a personal welcome email, with a review switch and hot lead alerts.

## The problem
Most welcome emails are one generic template, so founders, marketers and everyday users all get the same message and the same next step.

## How it works
```mermaid
flowchart LR
  n0(["Signup form"])
  n1["Settings"]
  n2["Build request"]
  n3{{"Ask Claude"}}
  n4["Read AI reply"]
  n5["Route the lead"]
  n6{"Auto-send on?"}
  n7["Send welcome email"]
  n8{"Hot lead?"}
  n9["Format hot lead alert"]
  n10["Send to Slack or Discord"]
  n11["Prepare lead row"]
  n12["Log to Google Sheet"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n5 --> n8
  n5 --> n11
  n6 -- yes --> n7
  n8 -- yes --> n9
  n9 --> n10
  n11 --> n12
```

1. A signup form (or your site's webhook) captures name, email, role, interest and source.
2. Claude picks a segment, scores the lead from 0 to 100 and writes a short plain-text welcome email with one next step.
3. Code checks the email address and decides the route.
4. With `send_mode: 'auto'` the email goes out through Gmail. With `'review'` it waits in the sheet.
5. Leads at or above the hot lead score ping the team. Every lead is logged to Google Sheets.

## What you need
- n8n (cloud or self-hosted)
- An Anthropic API key for the Claude calls
- A Gmail account connected to n8n (only used when `send_mode` is `auto`)
- A Google Sheet with these tabs:
  - `Leads` (output): [leads.csv](../../templates/leads.csv)
- A Slack or Discord incoming webhook URL for the alerts

## Settings to edit
Everything you might want to change lives in the **Settings** node at the start of the workflow:

- `segments`: who they are and the first step for each
- `send_mode`: review or auto
- `hot_lead_score`, `sender_name` and `product`
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` if you want a different Claude model

## What to measure
- Welcome email reply and click rate by segment
- Signup to activation rate
- Time to first contact for hot leads

## Built with
n8n Forms, Claude API, Gmail, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps for every workflow are in [SETUP.md](../../SETUP.md).
