# 09 Lead to personalized welcome email

**Pillar:** Email, CRM and lifecycle  
**Funnel stage:** Conversion and retention  
**Runs:** Form or website signup

Every signup gets a segment, a lead score and a personal welcome email, with a review switch and alerts for hot leads.

## Why I built it
Most welcome emails are one generic template, so founders, marketers and everyday users all get the same message and the same next step. I wanted each new signup to get a first email that fits who they are, with a human check before it goes out.

## How it works
```mermaid
flowchart LR
  n0(["Signup form"])
  n1["Settings"]
  n2["Build request"]
  n3{{"Ask AI"}}
  n4["Read AI reply"]
  n5["Route the lead"]
  n6{"Auto-send on?"}
  n7["Send welcome email"]
  n8{"Hot lead?"}
  n9["Format hot lead alert"]
  n10["Send to Slack or Discord"]
  n11["Prepare lead row"]
  n12["Log to Google Sheet"]
  n13["Shared settings"]
  n0 --> n13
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
  n13 --> n1
```

1. A signup form, or a webhook from the website, captures name, email, role, interest and source.
2. The AI step picks a segment, scores the lead from 0 to 100 and writes a short plain-text welcome email with one next step.
3. Code checks the email address and decides the route.
4. With `send_mode: 'auto'` the email goes out through Gmail. With `'review'` it waits in the sheet.
5. Leads at or above the hot lead score ping the team. Every lead is logged to Google Sheets.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key
- A Gmail account connected to n8n (only used when `send_mode` is `auto`)
- A Google Sheet with a `Leads` tab ([leads.csv](../../templates/leads.csv))
- [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify) imported first, with your sheet link and Slack or Discord webhook in them

## Making it yours
All settings live in the **Settings** node at the start:

- `segments`: who each segment is and its first step
- `send_mode`: review or auto
- `hot_lead_score`, `sender_name` and `product`

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- Welcome email reply and click rate by segment
- Signup to activation rate
- Time to first contact for hot leads

## Built with
n8n Forms, Claude API, Gmail, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
