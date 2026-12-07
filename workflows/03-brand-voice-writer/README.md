# 03 Brand voice writer

**Pillar:** Content creation  
**Funnel stage:** Awareness and consideration  
**Runs:** Form

One brief becomes drafts for an X post, an X thread, LinkedIn and Telegram or Discord, all in the brand voice and checked against the house rules.

## Why I built it
AI drafts usually sound generic and break the rules every brand I've worked with cares about: em dashes, hashtags, buzzwords. I kept rewriting them by hand. So I built a writer that checks its own work with plain code and fixes what fails before I ever see it.

## How it works
```mermaid
flowchart LR
  n0(["Content brief form"])
  n1["Settings"]
  n2["Build request"]
  n3{{"Ask AI"}}
  n4["Read AI reply"]
  n5["Brand rules check"]
  n6{"Passed brand check?"}
  n7["Build fix request"]
  n8{{"Ask AI to fix"}}
  n9["Read fixed drafts"]
  n10["Recheck brand rules"]
  n11["Prepare drafts"]
  n12["Format message"]
  n13["Send to Slack or Discord"]
  n14["Save drafts to Google Sheet"]
  n15["Shared settings"]
  n0 --> n15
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
  n15 --> n1
```

1. A form collects the topic, key facts, link and call to action.
2. The AI step writes all four formats using the brand voice, example posts and house rules.
3. A plain-code check (no AI) scans every draft for em dashes, hashtags, banned phrases and X's 280-character limit.
4. If anything fails, the model gets the exact list of problems and fixes the drafts once. Then the check runs again.
5. Drafts go to Slack or Discord and a Google Sheet, marked Passed or Needs a human edit.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key
- A Google Sheet with a `Drafts` tab ([drafts.csv](../../templates/drafts.csv))
- [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify) imported first, with your sheet link and Slack or Discord webhook in them

## Making it yours
All settings live in the **Settings** node at the start:

- `brand`: name, audience, voice, spelling and example posts

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- Minutes from brief to approved drafts
- Share of drafts approved with no edits
- Brand rule breaks that still reach the reviewer

## Where it comes from
I've built custom brand voice tools for the brands I managed, with house rules like no em dashes, no hashtags and sentence case. This is the version I'd hand to any team.

## Built with
n8n Forms, Claude API, JavaScript rule checks, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
