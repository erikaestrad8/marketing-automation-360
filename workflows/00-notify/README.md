# 00 Notify

**Used by:** every workflow that posts to Slack or Discord (01 to 15)

Posts every workflow's messages to Slack or Discord. The webhook lives here and nowhere else.

## Why it exists
Each workflow used to hold its own copy of the webhook URL and its own copy of the code that formats and splits messages for Slack and Discord: 15 copies of each. Now a workflow writes its message as plain text and hands it to this one.

## How it works
```mermaid
flowchart LR
  n0(["When called by another workflow"])
  n1["Settings"]
  n2["Split into messages"]
  n3["Send to Slack or Discord"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

1. A workflow hands over its message as plain text, with **bold** marked the standard way.
2. For Slack it converts the bold to Slack's style and sends one message.
3. For Discord it splits long messages at line breaks to stay under the 2,000 character limit.

## Run it yourself
1. Import this workflow before the others and save it.
2. Open **Settings**: set `notify_platform` to `slack` or `discord` and paste that channel's incoming webhook URL.
3. In each workflow, open the Slack or Discord node and pick `00 Notify`.

## Making it yours
- `notify_platform`: `slack` or `discord`
- `notify_webhook_url`: the incoming webhook for your channel

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
