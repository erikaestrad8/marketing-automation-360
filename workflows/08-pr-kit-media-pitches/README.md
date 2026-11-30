# 08 PR kit and media pitches

**Pillar:** PR and media relations  
**Funnel stage:** Awareness  
**Runs on:** Form

A press release in newswire format plus a personal pitch for every outlet on your media list. Drafts only, nothing auto-sent.

## The problem
Every announcement needs a release and a dozen tailored pitches. Teams send one generic email to everyone and get ignored.

## How it works
```mermaid
flowchart LR
  n0(["Announcement form"])
  n1["Settings"]
  n2["Read media list"]
  n3["Build press release request"]
  n4{{"Ask Claude: press release"}}
  n5["Read press release"]
  n6["Format press release"]
  n7["Send to Slack or Discord"]
  n8["One item per outlet"]
  n9["Build pitch request"]
  n10{{"Ask Claude: pitch"}}
  n11["Read pitch"]
  n12["Prepare pitch row"]
  n13["Save pitches"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n5 --> n8
  n6 --> n7
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n11 --> n12
  n12 --> n13
```

1. A form collects the facts, approved quote, dateline and links.
2. Claude writes the release in standard format. Missing facts are marked [NEEDS INPUT] instead of made up.
3. The workflow reads your media list and writes one pitch per outlet, angled to that outlet's beat and readers.
4. The release goes to Slack or Discord. Pitches go to a Pitches sheet with status Draft, not sent.

## What you need
- n8n (cloud or self-hosted)
- An Anthropic API key for the Claude calls
- A Google Sheet with these tabs:
  - `Media list` (input): [media-list.csv](../../templates/media-list.csv)
  - `Pitches` (output): [pitches.csv](../../templates/pitches.csv)
- A Slack or Discord incoming webhook URL for the alerts

## Settings to edit
Everything you might want to change lives in the **Settings** node at the start of the workflow:

- `company_name`, `boilerplate` and `media_contact`
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` if you want a different Claude model

## What to measure
- Pitch reply rate by tier
- Pieces of coverage per announcement
- Hours from final facts to release ready

## From my work
I've worked directly with crypto media like Chainwire and Cointelegraph on PR.

## Built with
n8n Forms, Google Sheets, Claude API, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps for every workflow are in [SETUP.md](../../SETUP.md).
