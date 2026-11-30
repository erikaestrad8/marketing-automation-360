# Marketing automation 360

I'm Erika Estrada, a marketing lead with 8+ years in Web3 and fintech at companies like EMURGO, NEAR Protocol and Paxful. For most of that time I've been the one person covering social, content, community, KOLs and PR at once. These are the automations I built so a small team can run every channel without dropping any of them.

There are twelve n8n workflows here, one for each part of the funnel: research, planning, content, social, localization, community, KOLs, PR, lifecycle email, paid, SEO and reporting. The AI steps run on the Claude API, and plain code checks the output before anything reaches a person.

## The funnel

```mermaid
flowchart LR
  subgraph OPS[Plan and measure]
    W01[01 Narrative radar]
    W02[02 Campaign brief]
    W12[12 Weekly report]
  end
  subgraph AWARE[Awareness]
    W04[04 Content calendar]
    W07[07 KOL scorecard]
    W08[08 PR kit]
    W11[11 SEO brief]
  end
  subgraph CONSIDER[Consideration]
    W03[03 Brand voice writer]
    W05[05 Localization QA]
  end
  subgraph CONVERT[Conversion]
    W10[10 Ad watchdog]
    W09[09 Welcome email]
  end
  subgraph RETAIN[Retention]
    W06[06 Community triage]
  end
  OPS --> AWARE --> CONSIDER --> CONVERT --> RETAIN
  RETAIN -. results .-> W12
```

## Workflows

| # | Pillar | Workflow | Runs on | What it does |
|---|---|---|---|---|
| 01 | Research and insights | [Narrative radar](workflows/01-narrative-radar) | Every Monday 9am | A weekly brief on what moved in your market, with content angles the team can post the same day. |
| 02 | Strategy and planning | [Campaign brief generator](workflows/02-campaign-brief-generator) | Form | A short form in, a full-funnel campaign brief out, with KPIs, channel plan, timeline and budget split. |
| 03 | Content creation | [Brand voice writer](workflows/03-brand-voice-writer) | Form | One brief becomes on-brand drafts for X, a thread, LinkedIn and Telegram or Discord, checked against your rules. |
| 04 | Social media operations | [Multi-account content calendar](workflows/04-multi-account-content-calendar) | Every day 4pm | Drafts tomorrow's posts for every account in its own voice, writes them into the calendar and sends one approval digest. |
| 05 | Localization | [Localization with back-translation QA](workflows/05-localization-back-translation-qa) | Form | Translate with a glossary, then translate back to English to catch meaning drift before a native speaker reviews it. |
| 06 | Community management | [Community triage and reply assistant](workflows/06-community-triage) | Webhook (your bot) | Sorts every Telegram or Discord message, drafts a reply from your FAQ and pings mods on scams and urgent issues. |
| 07 | Influencer and KOL marketing | [KOL performance scorecard](workflows/07-kol-performance-scorecard) | Every Monday 10am | Weekly KOL leaderboard with CPM, cost per engagement and cost per signup, sorted into keep, renegotiate or drop. |
| 08 | PR and media relations | [PR kit and media pitches](workflows/08-pr-kit-media-pitches) | Form | A press release in newswire format plus a personal pitch for every outlet on your media list. Drafts only, nothing auto-sent. |
| 09 | Email, CRM and lifecycle | [Lead to personalized welcome email](workflows/09-lead-to-welcome-email) | Form or website signup | Every signup gets a segment, a lead score and a personal welcome email, with a review switch and hot lead alerts. |
| 10 | Paid media | [Ad fatigue watchdog and copy refresh](workflows/10-ad-fatigue-watchdog) | Every day 8am | Spots ads with falling click rate or rising cost per conversion and writes three fresh variants for each one. |
| 11 | SEO and content strategy | [SEO content brief builder](workflows/11-seo-content-brief-builder) | Form | A keyword in, a writer-ready SEO brief out, built from real Google autocomplete searches and a competitor's headings. |
| 12 | Analytics and reporting | [Weekly marketing report](workflows/12-weekly-marketing-report) | Every Monday 8am | Week-over-week change for every channel and metric, written up as a report with wins, concerns and next steps. |

## How I build them

- **One Settings node per workflow.** Brand voice, house rules, targets, links and webhook URLs all sit at the start. Changing something never means hunting through nodes.
- **Prompts you can read.** Every AI step is a plain HTTP request to the Claude API, with the full prompt visible in the node before it. Switching models is a one-line change.
- **Code checks after the AI.** I don't trust a model to follow brand rules on its own. Glossary terms, scam patterns, character limits and score thresholds are all checked in plain JavaScript.
- **People approve anything that goes outside.** Pitches, welcome emails and social drafts wait for review by default.
- **Sample data included.** Workflows that read from a sheet or a webhook come with sample data pinned, so **Test workflow** works on the first click.

## Try them

1. Follow [SETUP.md](SETUP.md). It takes about 15 minutes the first time.
2. Upload [templates/marketing-automation-360-sheet.xlsx](templates/marketing-automation-360-sheet.xlsx) to Google Drive and open it as a Google Sheet. It has every tab and header the workflows use.
3. Import any `workflow.json` from the [workflows](workflows) folder into n8n.

## Built with

n8n, Claude API, Google Sheets, Gmail, Slack, Discord, RSS, Google autocomplete and JavaScript.

## Contact

- LinkedIn: [your LinkedIn URL]
- X: [your X handle]
- Email: [your email]

MIT licensed. Use them, adapt them and tell me what you build.
