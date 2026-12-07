# 16 KPI collector

**Pillar:** Analytics and reporting
**Funnel stage:** Ops layer
**Runs:** Every Monday 7am (or on demand)

Every Monday morning it counts last week's results from the other workflows' tabs and adds them to the KPI log, so the 8am weekly report covers every channel.

## Why I built it
A weekly report is only as good as the numbers someone remembers to copy in. Most weeks that someone is me, on Monday morning, between dashboards. The workflows already write everything they do to one sheet, so the counting can happen before anyone opens it.

## How it works
```mermaid
flowchart LR
  n0(["Every Monday 7am"])
  n1["Settings"]
  n2["Read KPI log"]
  n3["Read post log"]
  n4["Read community log"]
  n5["Read leads"]
  n6["Read pitches"]
  n7["Read KOL scorecard"]
  n8["Read ad performance"]
  n9["Read AI visibility log"]
  n10["Count last week"]
  n11["Add to KPI log"]
  n12["Shared settings"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n0 --> n12
  n9 --> n10
  n10 --> n11
  n12 --> n1
```

1. It runs every Monday at 7am, an hour before [workflow 12](../12-weekly-marketing-report) writes the report.
2. It reads eight tabs and counts last Monday to Sunday in your time zone:
   - posts published on X and LinkedIn, from the `Post log` ([workflow 15](../15-approved-post-publisher))
   - community messages, ones that need a person, and safety flags ([workflow 06](../06-community-triage))
   - signups, hot leads and the average lead score ([workflow 09](../09-lead-to-welcome-email))
   - pitches drafted ([workflow 08](../08-pr-kit-media-pitches))
   - KOL spend and signups ([workflow 07](../07-kol-performance-scorecard))
   - ad spend, clicks, conversions and cost per conversion (the `Ad performance` tab that [workflow 10](../10-ad-fatigue-watchdog) reads)
   - the brand's AI mention rate ([workflow 14](../14-ai-visibility-tracker))
3. A tab with no rows is skipped, so a workflow you don't use never shows up as a row of zeros.
4. Anything already in the KPI log for that week is left alone, so running it twice adds nothing.
5. The new rows go to the `KPI log` tab, ready for workflow 12.

## Run it yourself
- n8n (cloud or self-hosted)
- The shared Google Sheet, with a `KPI log` tab ([kpi-log.csv](../../templates/kpi-log.csv)) and the tabs it counts from. Missing or empty tabs are skipped.
- [00 Shared settings](../00-shared-settings) imported first, with your sheet link in it

No AI and no Slack or Discord webhook are needed. Sample rows are pinned to every sheet node, and `week_start` is set to the sample week, so **Test workflow** shows results on the first click.

## Making it yours
All settings live in the **Settings** node at the start:

- `week_start`: leave it empty to count last week, or set a Monday to backfill one week
- `timezone`: which Monday to Sunday counts as a week
- `hot_lead_score`: match it to workflow 09
- `ai_visibility_brand`: the brand name tracked in workflow 14

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- Minutes spent copying numbers into the weekly report (the goal is zero)
- Channels covered by the report each week

## Built with
n8n, Google Sheets, JavaScript

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
