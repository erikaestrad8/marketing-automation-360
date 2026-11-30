# 03 Brand voice writer

**Pillar:** Content creation  
**Funnel stage:** Awareness and consideration  
**Runs on:** Form

One brief becomes on-brand drafts for X, a thread, LinkedIn and Telegram or Discord, checked against your rules.

## The problem
AI drafts usually sound generic and break brand rules (em dashes, hashtags, buzzwords), so someone rewrites everything by hand.

## How it works
```mermaid
flowchart LR
  n0(["Content brief form"])
  n1["Settings"]
  n2["Build request"]
  n3{{"Ask Claude"}}
  n4["Read AI reply"]
  n5["Brand rules check"]
  n6{"Passed brand check?"}
  n7["Build fix request"]
  n8{{"Ask Claude to fix"}}
  n9["Read fixed drafts"]
  n10["Recheck brand rules"]
  n11["Prepare drafts"]
  n12["Format message"]
  n13["Send to Slack or Discord"]
  n14["Save drafts to Google Sheet"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 -- yes --> n11
  n6 -- no --> n7
  n7 --> n8
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n11 --> n12
  n11 --> n14
  n12 --> n13
```

1. A form collects the topic, key facts, link and call to action.
2. Claude writes four formats using your brand voice, example posts and house rules.
3. A plain-code check (no AI) scans every draft for em dashes, hashtags, banned phrases and X's 280-character limit.
4. If anything fails, Claude gets the exact list of problems and fixes the drafts once. Then the check runs again.
5. Drafts go to Slack or Discord and a Google Sheet, marked Passed or Needs a human edit.

## What you need
- n8n (cloud or self-hosted)
- An Anthropic API key for the Claude calls
- A Google Sheet with these tabs:
  - `Drafts` (output): [drafts.csv](../../templates/drafts.csv)
- A Slack or Discord incoming webhook URL for the alerts

## Settings to edit
Everything you might want to change lives in the **Settings** node at the start of the workflow:

- `brand`: name, audience, voice, spelling and example posts
- `house_rules` and `banned_phrases`
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` if you want a different Claude model

## What to measure
- Minutes from brief to approved drafts
- Share of drafts approved without edits
- Brand rule violations that reach the reviewer

## From my work
I built custom brand voice writing tools for the brands I managed, with house rules like no em dashes, no hashtags and sentence case.

## Built with
n8n Forms, Claude API, JavaScript rule checks, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps for every workflow are in [SETUP.md](../../SETUP.md).
