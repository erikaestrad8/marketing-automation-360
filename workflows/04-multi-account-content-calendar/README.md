# 04 Multi-account content calendar

**Pillar:** Social media operations  
**Funnel stage:** Awareness  
**Runs on:** Every day 4pm

Drafts tomorrow's posts for every account in its own voice, writes them into the calendar and sends one approval digest.

## The problem
Running several brand accounts means switching voices all day. Drafting from a calendar is repetitive, and approvals get lost in DMs.

## How it works
```mermaid
flowchart LR
  n0(["Test run"])
  n1(["Every day 4pm"])
  n2["Settings"]
  n3["Read content calendar"]
  n4["Pick posts to draft"]
  n5["Build request"]
  n6{{"Ask Claude"}}
  n7["Read AI reply"]
  n8["Build approval digest"]
  n9["Send to Slack or Discord"]
  n10["Prepare row update"]
  n11["Write drafts to calendar"]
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

1. Runs daily at 4pm and reads the Calendar tab of your Google Sheet.
2. Picks rows with status Brief that are due tomorrow or overdue.
3. Claude drafts each post using that account's voice, rules and platform length limit, plus an alternative take.
4. Drafts are written back to the same row with status Needs review.
5. The team gets one digest in Slack or Discord with every draft and its row number.

## What you need
- n8n (cloud or self-hosted)
- An Anthropic API key for the Claude calls
- A Google Sheet with these tabs:
  - `Calendar` (input and output): [calendar.csv](../../templates/calendar.csv)
- A Slack or Discord incoming webhook URL for the alerts

## Settings to edit
Everything you might want to change lives in the **Settings** node at the start of the workflow:

- `accounts`: one block per account with platform, voice and rules
- `days_ahead`
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` if you want a different Claude model

## What to measure
- Hours per week spent drafting
- Posts shipped on schedule (%)
- Average time a draft waits for approval

## From my work
I managed eight X accounts plus LinkedIn on my own across six brands, with a combined audience of 300k+.

## Built with
n8n, Google Sheets, Claude API, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps for every workflow are in [SETUP.md](../../SETUP.md).
