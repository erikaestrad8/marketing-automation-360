# 11 SEO content brief builder

**Pillar:** SEO and content strategy  
**Funnel stage:** Awareness  
**Runs:** Form, and every hour from the SEO queue

A keyword goes in and a writer-ready SEO brief comes out, built from real Google autocomplete searches and a competitor's headings.

## Why I built it
Writers often get a keyword and nothing else. The article misses search intent, skips the questions people actually ask and never links back to the product. I wanted every writer to start from a proper brief based on real search data.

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
  n9{{"Ask AI"}}
  n10["Read AI reply"]
  n11["Render brief"]
  n12["Format message"]
  n13["Send to Slack or Discord"]
  n14["Log to Google Sheet"]
  n15(["Every hour"])
  n16["Read seo queue"]
  n17["Pick input"]
  n18["Queue row done"]
  n19["Update seo queue"]
  n20["Shared settings"]
  n0 --> n20
  n1 --> n16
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
  n15 --> n20
  n16 --> n17
  n17 --> n2
  n14 --> n18
  n18 --> n19
  n20 --> n1
```

1. A form takes the keyword, audience, page goal and an optional competitor URL. Every hour it also takes the oldest `Queued` row from the `SEO queue` tab, which [workflow 14](../14-ai-visibility-tracker) fills with keywords where the brand is missing from AI answers.
2. It asks Google autocomplete for 7 variations of the keyword and collects the related searches.
3. If there's a competitor URL, it fetches the page and pulls the title, headings and rough word count.
4. The AI step writes the brief: intent, titles, meta description, outline, FAQs, internal links and how to beat the competitor.
5. The brief goes to Slack or Discord and Google Sheets. A queued keyword's row is marked Done.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key
- A Google Sheet with a `SEO briefs` tab ([seo-briefs.csv](../../templates/seo-briefs.csv)) and a `SEO queue` tab ([seo-queue.csv](../../templates/seo-queue.csv))
- [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify) imported first, with your sheet link and Slack or Discord webhook in them

## Making it yours
All settings live in the **Settings** node at the start:

- `site` and `language`
- `existing_pages`: pages the brief may link to

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- Time to produce a brief
- Rankings and clicks for briefed pages after 60 to 90 days
- Editing rounds per article

## Built with
n8n Forms, Google autocomplete, HTTP and HTML parsing, Claude API, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
