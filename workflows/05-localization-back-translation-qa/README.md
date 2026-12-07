# 05 Localization with back-translation QA

**Pillar:** Localization  
**Funnel stage:** Consideration  
**Runs:** Form

It translates with a glossary, then translates back to English to catch any drift in meaning before a native speaker reviews it.

## Why I built it
I've managed Japanese market localization without speaking Japanese. When nobody on the team reads the language, mistakes in facts, promises or tone can go live unnoticed. Back-translation gives me a way to check meaning myself before the copy reaches a native reviewer.

## How it works
```mermaid
flowchart LR
  n0(["Localization request form"])
  n1["Settings"]
  n2["One item per language"]
  n3["Build translation request"]
  n4{{"Ask AI: translate"}}
  n5["Read translation"]
  n6["Build back-translation request"]
  n7{{"Ask AI: back-translate"}}
  n8["Read review"]
  n9["Glossary check and status"]
  n10["Format message"]
  n11["Send to Slack or Discord"]
  n12["Log to Google Sheet"]
  n13["Shared settings"]
  n0 --> n13
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n9 --> n10
  n9 --> n12
  n10 --> n11
  n13 --> n1
```

1. A form takes the English copy, the target languages and the content type.
2. The AI step translates each language using the style notes, approved terms and do-not-translate list.
3. A second, separate request translates it back to English and lists every change in meaning by severity.
4. Code checks the glossary and sets a status: Ready for native review, or Needs fixes before review.
5. Results go to Slack or Discord and a Localization sheet for the native reviewer.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key
- A Google Sheet with a `Localization` tab ([localization.csv](../../templates/localization.csv))
- [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify) imported first, with your sheet link and Slack or Discord webhook in them

## Making it yours
All settings live in the **Settings** node at the start:

- `language_style`: tone and format per language
- `glossary.do_not_translate` and `glossary.preferred_terms`
- `pass_score`: the fidelity score needed to pass

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- Turnaround time per localized asset
- Corrections requested by native reviewers
- Errors found after publishing

## Built with
n8n Forms, Claude API, JavaScript glossary checks, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
