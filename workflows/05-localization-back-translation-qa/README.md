# 05 Localization with back-translation QA

**Pillar:** Localization  
**Funnel stage:** Consideration  
**Runs on:** Form

Translate with a glossary, then translate back to English to catch meaning drift before a native speaker reviews it.

## The problem
Marketing teams ship copy in languages nobody on the team reads. Mistakes in facts, promises or tone go live because nobody can check.

## How it works
```mermaid
flowchart LR
  n0(["Localization request form"])
  n1["Settings"]
  n2["One item per language"]
  n3["Build translation request"]
  n4{{"Ask Claude: translate"}}
  n5["Read translation"]
  n6["Build back-translation request"]
  n7{{"Ask Claude: back-translate"}}
  n8["Read review"]
  n9["Glossary check and status"]
  n10["Format message"]
  n11["Send to Slack or Discord"]
  n12["Log to Google Sheet"]
  n0 --> n1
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
```

1. A form takes the English copy, target languages and content type.
2. Claude translates each language with your style notes, approved terms and do-not-translate list.
3. A second, independent Claude request translates it back to English and lists every change in meaning by severity.
4. Code checks the glossary and sets a status: Ready for native review, or Needs fixes before review.
5. Results go to Slack or Discord and a Localization sheet for the native reviewer.

## What you need
- n8n (cloud or self-hosted)
- An Anthropic API key for the Claude calls
- A Google Sheet with these tabs:
  - `Localization` (output): [localization.csv](../../templates/localization.csv)
- A Slack or Discord incoming webhook URL for the alerts

## Settings to edit
Everything you might want to change lives in the **Settings** node at the start of the workflow:

- `language_style`: tone and format per language
- `glossary.do_not_translate` and `glossary.preferred_terms`
- `pass_score`: fidelity score needed to pass
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` if you want a different Claude model

## What to measure
- Turnaround time per localized asset
- Corrections requested by native reviewers
- Errors found after publishing

## From my work
I've managed Japanese market localization workflows without speaking Japanese.

## Built with
n8n Forms, Claude API, JavaScript glossary checks, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps for every workflow are in [SETUP.md](../../SETUP.md).
