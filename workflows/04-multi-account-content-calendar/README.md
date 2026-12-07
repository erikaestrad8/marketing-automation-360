# 04 Multi-account content calendar

**Pillar:** Social media operations  
**Funnel stage:** Awareness  
**Runs:** Every day 4pm

Every afternoon it drafts tomorrow's posts for each account in that account's own voice, writes them into the calendar and sends one approval digest.

## Why I built it
I've run eight X accounts plus LinkedIn across six brands on my own. Switching voices all day is tiring, drafting from a calendar is repetitive and approvals get lost in DMs. This gives me first drafts for every account and one place to approve them.

## How it works
```mermaid
flowchart LR
  n0(["Every day 4pm"])
  n1["Settings"]
  n2["Read content calendar"]
  n3["Pick posts to draft"]
  n4["Build request"]
  n5{{"Ask AI"}}
  n6["Read AI reply"]
  n7["Build approval digest"]
  n8["Send to Slack or Discord"]
  n9["Prepare row update"]
  n10["Write drafts to calendar"]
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

1. At 4pm it reads the Calendar tab of the Google Sheet.
2. It picks rows with status Brief that are due tomorrow or overdue.
3. The AI step drafts each post using that account's voice, rules and platform length limit, plus an alternative take.
4. Drafts are written back to the same row with status Needs review.
5. The team gets one digest in Slack or Discord with every draft and its row number.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key
- A Google Sheet with a `Calendar` tab ([calendar.csv](../../templates/calendar.csv)), used for both input and output
- [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify) imported first, with your sheet link and Slack or Discord webhook in them

## Making it yours
All settings live in the **Settings** node at the start:

- `accounts`: one block per account with platform, voice and rules
- `days_ahead`

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- Hours per week spent drafting
- Share of posts shipped on schedule
- Average time a draft waits for approval

## Where it comes from
Eight X accounts plus LinkedIn, six brands, a combined audience of 300k+, run as a team of one.

## Built with
n8n, Google Sheets, Claude API, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
