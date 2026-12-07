# 14 AI visibility tracker

**Pillar:** Research and insights  
**Funnel stage:** Ops layer  
**Runs:** Every Monday 9am (or on demand)

Every week it checks whether your brand and its leaders come up when people ask AI assistants the questions your clients ask, and which competitors come up instead.

## Why I built it
More clients now ask an AI assistant for a shortlist before they ever search Google or ask a friend. If the brand isn't in that answer, it isn't on the shortlist, and nobody on the team would know. I wanted a weekly number for how often the brand and founder get recommended, who gets recommended instead, and which sites the AI is reading, so the team knows what to publish and where to get listed.

## How it works
```mermaid
flowchart LR
  n0(["Every Monday 9am"])
  n1["Settings"]
  n2["Read visibility log"]
  n3["Build Claude requests"]
  n4{{"Ask Claude (web search)"}}
  n5["Read Claude answers"]
  n6["Collect Claude answers"]
  n7{"Perplexity on?"}
  n8["Build Perplexity requests"]
  n9{{"Ask Perplexity"}}
  n10["Read Perplexity answers"]
  n11["Add Perplexity answers"]
  n12{"OpenAI on?"}
  n13["Build OpenAI requests"]
  n14{{"Ask OpenAI"}}
  n15["Read OpenAI answers"]
  n16["Add OpenAI answers"]
  n17["Analyze answers"]
  n18["Save to AI visibility log"]
  n19["Compare with last week"]
  n20["Build summary request"]
  n21{{"Ask AI: summary"}}
  n22["Read summary"]
  n23["Prepare summary row"]
  n24["Save to AI visibility summary"]
  n25["Format digest"]
  n26["Send to Slack or Discord"]
  n27["Prepare SEO queue"]
  n28["Add to SEO queue"]
  n29["Prepare founder prompts"]
  n30["Add to founder prompts"]
  n31["Shared settings"]
  n0 --> n31
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 -- yes --> n8
  n7 -- no --> n12
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n11 --> n12
  n12 -- yes --> n13
  n12 -- no --> n17
  n13 --> n14
  n14 --> n15
  n15 --> n16
  n16 --> n17
  n17 --> n18
  n17 --> n19
  n19 --> n20
  n20 --> n21
  n21 --> n22
  n22 --> n23
  n22 --> n25
  n22 --> n27
  n22 --> n29
  n23 --> n24
  n25 --> n26
  n27 --> n28
  n29 --> n30
  n31 --> n1
```

1. It runs every Monday at 9am, or whenever I trigger it by hand.
2. It reads the log tab first, so it has last week's results to compare against.
3. It makes one request per prompt for each switched-on engine. Claude always runs, with web search so answers reflect the live web. Perplexity (Sonar) and OpenAI are optional, and each one is skipped by its own switch when turned off.
4. Every question goes in exactly as written, with no system prompt and no mention of the brand.
5. Plain code (no AI) reads each answer and checks:
   - whether each tracked name was mentioned (name and aliases, case doesn't matter)
   - where its first mention ranks among the names in the answer
   - which competitors were mentioned
   - which URLs were cited, and whether the brand's own site was one of them
6. Code works out this week's mention rate per name and per engine, and the change against the most recent earlier week in the log.
7. The AI writes a short summary from the logged numbers only: share of voice against competitors, the prompts where the brand is missing, the sites AI keeps citing, and 3 to 5 concrete actions.
8. Every answer goes to the `AI visibility log` tab, the weekly numbers go to `AI visibility summary`, and a digest goes to Slack or Discord.
9. It hands work on. Up to 3 SEO keywords for prompts where the brand is missing go to the `SEO queue` tab, and [workflow 11](../11-seo-content-brief-builder) turns each into a brief. Up to 3 questions for the founder go to the `Founder prompts` tab; once the founder answers one, [workflow 13](../13-personal-brand-voice-engine) turns it into posts.

A failed engine call is logged as "No answer" and left out of the mention rate, so one timeout doesn't look like a drop in visibility.

## Run it yourself
- n8n (cloud or self-hosted)
- An Anthropic API key. Web search costs extra per search on top of tokens, so `max_searches` caps it per question.
- Optional: a Perplexity API key and an OpenAI API key
- A Google Sheet with these tabs:
  - `AI visibility log` (input and output): [ai-visibility-log.csv](../../templates/ai-visibility-log.csv)
  - `AI visibility summary` (output): [ai-visibility-summary.csv](../../templates/ai-visibility-summary.csv)
  - `SEO queue` (output): [seo-queue.csv](../../templates/seo-queue.csv)
  - `Founder prompts` (output): [founder-prompts.csv](../../templates/founder-prompts.csv)
- [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify) imported first, with your sheet link and Slack or Discord webhook in them

The sample brand, founder and competitors are made up, and last week's log is pinned as sample data, so **Test workflow** runs on the first click.

## Making it yours
All settings live in the **Settings** node at the start:

- `tracked`: your brand and the people you want recommended, each with aliases, a type (brand or person) and the website domain
- `competitors`: names and aliases
- `prompts`: questions written the way a real client would ask them, each with a market and a category. Never name the brand in a prompt. The workflow stops with an error if one does.
- `engines`: `max_searches` for Claude, plus an on/off switch and model for Perplexity and OpenAI
- `timezone`: so each run is filed under the right Monday
- `queues`: turn the SEO and founder hand-offs on or off, and set `founder_leader` to a leader in workflow 13's Settings

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- Mention rate for the brand and founder, week over week, per engine
- Share of voice against the top competitor
- Number of client prompts where the brand is missing
- Answers that cite the brand's own site

## Built with
n8n, Claude API with web search, Perplexity API, OpenAI API, JavaScript analysis, Google Sheets, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
