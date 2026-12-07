# 13 Personal brand voice engine

**Pillar:** Content creation  
**Funnel stage:** Awareness  
**Runs:** Form, and every hour from Founder prompts

A leader's raw thinking goes in (a voice note, a podcast transcript, event notes or a rough idea) and posts come out in that person's own voice for LinkedIn, X and Instagram, ready for approval.

## Why I built it
Founders and executives have plenty to say. The hard part is turning a voice note or a podcast answer into posts that sound like them, not like a ghostwriter or a generic AI. Getting it wrong is costly: one off-voice post, or one line a compliance team would never approve, and the leader stops trusting the process. I wanted drafts that start from their own words, match their past posts and get checked before anyone has to read them.

## How it works
```mermaid
flowchart LR
  n0(["Personal brand input"])
  n1["Settings"]
  n2["Build ideas request"]
  n3{{"Ask AI: ideas"}}
  n4["Read ideas"]
  n5["Split into ideas"]
  n6["Build draft request"]
  n7{{"Ask AI: draft"}}
  n8["Read drafts"]
  n9["Split into drafts"]
  n10["Rules check"]
  n11["Build voice score request"]
  n12{{"Ask AI: voice score"}}
  n13["Read voice score"]
  n14{"Ready for approval?"}
  n15["Build fix request"]
  n16{{"Ask AI to fix"}}
  n17["Read fixed draft"]
  n18["Recheck rules"]
  n19["Prepare rows"]
  n20["Save drafts to Google Sheet"]
  n21["Format digest"]
  n22["Send to Slack or Discord"]
  n23(["Every hour"])
  n24["Read founder prompts"]
  n25["Pick input"]
  n26["Queue row done"]
  n27["Update founder prompts"]
  n28["Shared settings"]
  n0 --> n28
  n1 --> n24
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n11 --> n12
  n12 --> n13
  n13 --> n14
  n14 -- yes --> n19
  n14 -- yes --> n21
  n14 -- no --> n15
  n15 --> n16
  n16 --> n17
  n17 --> n18
  n18 --> n19
  n18 --> n21
  n19 --> n20
  n21 --> n22
  n23 --> n28
  n24 --> n25
  n25 --> n2
  n20 --> n26
  n26 --> n27
  n28 --> n1
```

1. A form takes the leader's name, the source type, the source text, the platforms and anything to avoid. Every hour it also takes `Founder prompts` rows marked `Ready`: [workflow 14](../14-ai-visibility-tracker) writes a question, the leader writes the answer in their own words, and only that answer is used as the source.
2. The AI step pulls 3 to 5 post ideas from the source. Each idea has a core point, an angle for the leader's audience, a hook and a word-for-word quote from the source.
3. Each idea becomes its own item and gets drafted for every platform in the leader's voice, using their past posts as style examples. Requests go out one every 1.5 seconds.
4. Plain code (no AI) checks every draft for em dashes, hashtags, banned phrases, the compliance terms for the leader's industry, client names that aren't cleared, and the length limit for each platform.
5. A separate AI request scores the drafts from 1 to 10 on how much they sound like the past posts, with one sentence on what to change. It scores all of an idea's platform drafts in one request, so a run makes a third as many scoring calls.
6. Drafts that fail a rule or score under 7 get one fix pass, then the rules check runs again. There is never a second fix pass.
7. Every draft goes to the `Personal brand drafts` sheet with status Waiting for approval and its own row_id, and one digest grouped by idea goes to Slack or Discord. Change a row to Approved and [workflow 15](../15-approved-post-publisher) posts it to X or LinkedIn.

Every prompt tells the AI to use only the source text and the leader profile. Anything missing is marked [NEEDS INPUT] for the reviewer to fill.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key
- A Google Sheet with a `Personal brand drafts` tab ([personal-brand-drafts.csv](../../templates/personal-brand-drafts.csv)) and a `Founder prompts` tab ([founder-prompts.csv](../../templates/founder-prompts.csv))
- [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify) imported first, with your sheet link and Slack or Discord webhook in them

A sample submission for a fictional leader is pinned to the form, so **Test workflow** runs on the first click.

## Making it yours
All settings live in the **Settings** node at the start:

- `leaders`: one block per leader with role, company, industry, audience, platforms, voice, signature phrases, topics they own, topics to avoid, client names that aren't cleared, and 3 to 5 past posts. The form's Leader field must match a name here.
- `compliance_rules`: rules and banned terms by industry. Wealth and advisory and luxury are included.
- `platform_rules`: word and character limits for LinkedIn, X and Instagram
- `voice_score_min`: the score a draft needs to skip the fix pass (7 by default)
- `ideas_min` and `ideas_max`

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- Share of drafts the leader approves with no edits
- Average voice score, and how it moves as past posts get updated
- Minutes from source to approved posts
- Compliance issues that still reach the reviewer

## Built with
n8n Forms, Claude API, JavaScript rule and compliance checks, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
