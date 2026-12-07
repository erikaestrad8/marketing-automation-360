# 15 Approved post publisher

**Pillar:** Social media operations  
**Funnel stage:** Awareness  
**Runs:** Every 15 minutes (or on demand)

It posts the drafts you approved to X and LinkedIn, then writes the status and the link to the live post back to the sheet.

## Why I built it
My drafting workflows stop at "Needs review" on purpose. A person approves anything that goes outside. But once a post is approved, copying it into X and LinkedIn by hand is the slow, error-prone part. I wanted approval to be one cell in a sheet, and the posting to happen on its own.

## How it works
```mermaid
flowchart LR
  n0(["Every 15 minutes"])
  n1["Settings"]
  n2["Read calendar"]
  n3["Read personal brand drafts"]
  n4["Pick approved posts"]
  n5{"Dry run?"}
  n6["Collect posts"]
  n7{"Any X posts?"}
  n8["Split X posts"]
  n9{{"Post to X"}}
  n10["Read X results"]
  n11["Add X results"]
  n12{"Any LinkedIn posts?"}
  n13["Split LinkedIn posts"]
  n14{{"Post to LinkedIn"}}
  n15["Read LinkedIn results"]
  n16["Add LinkedIn results"]
  n17["Record results"]
  n18["Calendar updates"]
  n19["Update calendar"]
  n20["Personal brand updates"]
  n21["Update personal brand drafts"]
  n22["Post log rows"]
  n23["Add to post log"]
  n24["Format digest"]
  n25["Send to Slack or Discord"]
  n26["Shared settings"]
  n0 --> n26
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 -- yes --> n24
  n5 -- no --> n6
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
  n17 --> n24
  n17 --> n18
  n17 --> n20
  n17 --> n22
  n22 --> n23
  n18 --> n19
  n20 --> n21
  n24 --> n25
  n26 --> n1
```

1. Every 15 minutes it reads the Calendar tab (from workflow 04) and the Personal brand drafts tab (from workflow 13).
2. It picks rows with status **Approved**, but only for the accounts and leaders listed in Settings. Another leader's post never goes out on the connected account.
3. Plain code (no AI) holds back anything that isn't ready:
   - drafts with [NEEDS INPUT] gaps
   - X posts over 280 characters
   - empty drafts and rows without a row_id
   - platforms that aren't connected, like Instagram
4. **Dry run is on by default.** It only sends a digest of what it would post and changes nothing in the sheet.
5. With dry run off, it posts each ready draft to X or LinkedIn, up to `max_posts_per_run` per run. The rest stay Approved for the next run.
6. Each row gets a new status: Posted, Post failed with the reason, or Not posted with the reason. Calendar rows get the post link in notes. Personal brand rows get it in post_url.
7. Every live post is added to the `Post log` tab, which [workflow 16](../16-kpi-collector) counts for the weekly report.
8. A digest goes to Slack or Discord with the links to every live post and anything that didn't go out.

A failed post is recorded instead of stopping the run. To try again, fix the draft and set the status back to Approved.

## Run it yourself
- n8n (cloud or self-hosted)
- An X developer account with an app that can post, connected in n8n as an X OAuth2 credential
- A LinkedIn credential in n8n, signed in with your own profile
- The Google Sheet from workflows 04 and 13, with these tabs:
  - `Calendar` (input and output): [calendar.csv](../../templates/calendar.csv)
  - `Personal brand drafts` (input and output): [personal-brand-drafts.csv](../../templates/personal-brand-drafts.csv)
  - `Post log` (output): [post-log.csv](../../templates/post-log.csv)
- [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify) imported first, with your sheet link and Slack or Discord webhook in them

Sample rows are pinned to both sheet nodes, and dry run is on, so **Test workflow** runs on the first click without posting anything.

## Making it yours
All settings live in the **Settings** node at the start:

- `dry_run`: leave it on until a dry run shows exactly what you expect
- `calendar.accounts`: Calendar account names and the platform each one posts to (`x` or `linkedin`). They match workflow 04's accounts, so briefs from workflow 01 flow all the way through.
- `personal_brand.leaders`: the leaders whose X and LinkedIn accounts are connected
- `approved_status`, `max_posts_per_run` and `x_max_chars`

On **Post to LinkedIn**, choose your profile in the Person field once.

Shared values (the Google Sheet link, AI model, house rules and the Slack or Discord webhook) are set once, in [00 Shared settings](../00-shared-settings) and [00 Notify](../00-notify).

## How I measure it
- Minutes from approval to live post
- Posts held back by a check, and why
- Failed posts per week

## Built with
n8n, X API, LinkedIn API, Google Sheets, JavaScript checks, Slack or Discord

## Files
- [`workflow.json`](workflow.json): import this into n8n

Setup steps are in [SETUP.md](../../SETUP.md).
