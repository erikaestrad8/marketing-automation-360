# 08 PR kit and media pitches

**Pillar:** PR and media relations  
**Funnel stage:** Awareness  
**Runs:** Form

It produces a press release in newswire format plus a personal pitch for every outlet on the media list. Everything stays a draft and nothing is sent automatically.

## Why I built it
Every announcement needs a release and a dozen tailored pitches. Under time pressure, teams send one generic email to everyone and get ignored. I wanted every outlet to get a pitch written for its beat, without losing a day to it.

## How it works
```mermaid
flowchart LR
  n0(["Announcement form"])
  n1["Settings"]
  n2["Read media list"]
  n3["Build press release request"]
  n4{{"Ask AI: press release"}}
  n5["Read press release"]
  n6["Format press release"]
  n7["Send to Slack or Discord"]
  n8["One item per outlet"]
  n9["Build pitch request"]
  n10{{"Ask AI: pitch"}}
  n11["Read pitch"]
  n12["Prepare pitch row"]
  n13["Save pitches"]
  n14["Shared settings"]
  n0 --> n14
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
  n14 --> n1
```

1. A form collects the facts, the approved quote, the dateline and links.
2. The AI step writes the release in standard format. Missing facts are marked [NEEDS INPUT] rather than made up.
3. It reads the media list and writes one pitch per outlet, angled to that outlet's beat and readers.
4. The release goes to Slack or Discord. Pitches go to a Pitches sheet with status Draft, not sent.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key
- A Google Sheet with these tabs:
  - `Media list` (input): [media-list.csv](../../templates/media-list.csv)
  - `Pitches` (output): [pitches.csv](../../templates/pitches.csv)
- [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify) imported first, with your sheet link and Slack or Discord webhook in them

## Making it yours
All settings live in the **Settings** node at the start:

- `company_name`, `boilerplate` and `media_contact`

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- Pitch reply rate by tier
- Pieces of coverage per announcement
- Hours from final facts to a release that's ready

## Where it comes from
I've worked directly with crypto media like Chainwire and Cointelegraph on PR.

## Built with
n8n Forms, Google Sheets, Claude API, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
