# 11 SEO content brief builder

**Pillar:** SEO and content strategy  
**Funnel stage:** Awareness  
**Runs on:** Form

A keyword in, a writer-ready SEO brief out, built from real Google autocomplete searches and a competitor's headings.

## The problem
Writers get a keyword and nothing else, so articles miss search intent, skip the questions people actually ask and never link to the product.

## How it works
```mermaid
flowchart LR
  n0(["SEO brief form"])
  n1["Settings"]
  n2["Build query variations"]
  n3["Google autocomplete"]
  n4["Collect related searches"]
  n5{"Competitor URL given?"}
  n6["Fetch competitor page"]
  n7["Extract headings"]
  n8["Build request"]
  n9{{"Ask Claude"}}
  n10["Read AI reply"]
  n11["Render brief"]
  n12["Format message"]
  n13["Send to Slack or Discord"]
  n14["Log to Google Sheet"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 -- yes --> n6
  n5 -- no --> n8
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n11 --> n12
  n11 --> n14
  n12 --> n13
```

1. A form takes the keyword, audience, page goal and an optional competitor URL.
2. The workflow asks Google autocomplete for 7 variations of the keyword and collects the related searches.
3. If a competitor URL is given, it fetches the page and pulls the title, headings and rough word count.
4. Claude writes the brief: intent, titles, meta description, outline, FAQs, internal links and how to beat the competitor.
5. The brief goes to Slack or Discord and Google Sheets.

## What you need
- n8n (cloud or self-hosted)
- An Anthropic API key for the Claude calls
- A Google Sheet with these tabs:
  - `SEO briefs` (output): [seo-briefs.csv](../../templates/seo-briefs.csv)
- A Slack or Discord incoming webhook URL for the alerts

## Settings to edit
Everything you might want to change lives in the **Settings** node at the start of the workflow:

- `site` and `language`
- `existing_pages`: pages the brief may link to
- `notify_platform`, `notify_webhook_url` and `sheet_url`
- `anthropic_model` if you want a different Claude model

## What to measure
- Time to produce a brief
- Rankings and clicks for briefed pages after 60 to 90 days
- Editing rounds per article

## Built with
n8n Forms, Google autocomplete, HTTP and HTML parsing, Claude API, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps for every workflow are in [SETUP.md](../../SETUP.md).
