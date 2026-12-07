# 00 Shared settings

**Used by:** every workflow, 01 to 16

The values every workflow shares, kept in one place: the Google Sheet link, the AI model and the house writing rules.

## Why it exists
These values used to be repeated in every workflow's Settings node: the sheet link 16 times and the house rules 8 times. Changing the model or a banned phrase meant editing every copy, and copies drift. Now each workflow calls this one first, from its **Shared settings** node, and adds its own brand settings on top.

## How it works
```mermaid
flowchart LR
  n0(["When called by another workflow"])
  n1["Shared settings"]
  n0 --> n1
```

1. A workflow calls it from its **Shared settings** node.
2. It returns the sheet link, model, house rules and banned phrases.
3. The workflow's own **Settings** node adds its brand voice, targets and links on top, so every later step reads one set of settings.

## Run it yourself
1. Import this workflow before the others and save it.
2. Open **Shared settings** and paste your Google Sheet link.
3. In each workflow, open the **Shared settings** node and pick `00 Shared settings`.

## Making it yours
- `sheet_url`: your copy of [the template sheet](../../templates/marketing-automation-360-sheet.xlsx)
- `anthropic_model`: one change switches the model for every workflow
- `house_rules` and `banned_phrases`: the writing rules every AI draft must follow

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
