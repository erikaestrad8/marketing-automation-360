# Setup

This is how I set up every workflow in this repo. The first one takes about 15 minutes. After that, each new workflow takes 2 or 3 minutes.

## 1. Get n8n

Pick one:

- **n8n Cloud**: sign up at n8n.io. Nothing to install.
- **On your own computer**: install Node.js, then run `npx n8n` in a terminal and open http://localhost:5678.

## 2. Add your credentials in n8n

Go to **Credentials > Add credential** and create these once. Every workflow reuses them.

| Credential | Type in n8n | What to enter | Used by |
|---|---|---|---|
| Anthropic API key | **Header Auth** | Name: `x-api-key`. Value: your key from console.anthropic.com | Every **Ask AI** node, plus **Ask Claude (web search)** in workflow 14 |
| Google Sheets | **Google Sheets OAuth2 API** | Sign in with Google | Every Google Sheets node |
| Gmail | **Gmail OAuth2** | Sign in with Google | Only workflow 09 |
| Perplexity API key (optional) | **Header Auth** | Name: `Authorization`. Value: `Bearer ` followed by your key from perplexity.ai | Only **Ask Perplexity** in workflow 14, when it's switched on |
| OpenAI API key (optional) | **Header Auth** | Name: `Authorization`. Value: `Bearer ` followed by your key from platform.openai.com | Only **Ask OpenAI** in workflow 14, when it's switched on |
| X | **X OAuth2 API** | Create an app at developer.x.com with read and write access, paste its client ID and secret into n8n, then connect your account | Only **Post to X** in workflow 15 |
| LinkedIn | **LinkedIn OAuth2 API** | Sign in with LinkedIn. Then choose your profile in the Person field on **Post to LinkedIn** | Only **Post to LinkedIn** in workflow 15 |

Workflow 14 uses Claude's web search tool so answers reflect the live web. Web search is billed per search on top of tokens. `max_searches` in that workflow's Settings caps how many searches Claude can run per question, and the number of prompts sets how many questions go out each week.

Slack and Discord don't need a credential. Every workflow posts through [00 Notify](workflows/00-notify), so you paste one incoming webhook URL there, once:

- **Slack**: create an app at api.slack.com/apps, turn on Incoming Webhooks and add one for your channel.
- **Discord**: open the channel settings, then Integrations > Webhooks > New Webhook > Copy URL.

## 3. Make the Google Sheet

1. Upload `templates/marketing-automation-360-sheet.xlsx` to Google Drive.
2. Open it, then go to **File > Save as Google Sheets**.
3. Copy the URL of the new Google Sheet. You'll paste it once, into [00 Shared settings](workflows/00-shared-settings).

The file has every tab the workflows read from or write to, with the right headers. Input tabs (Calendar, KOL tracker, Media list, Ad performance, KPI log) include sample rows. Single tabs are also in `templates/` as CSV files.

## 4. Import a workflow

Import `00 Shared settings` and `00 Notify` first. Paste your sheet link into the first and your webhook into the second, then save both. Every other workflow calls them.

1. In n8n, create a new workflow.
2. Open the menu (three dots, top right) and choose **Import from File**.
3. Pick the `workflow.json` file from the workflow's folder.

## 5. Connect it

1. Open the **Shared settings** node and pick `00 Shared settings`. On each Slack or Discord node, pick `00 Notify`.
2. Open the **Settings** node and edit the brand and workflow settings. The sheet link, model, house rules and webhook already come from the two 00 workflows.
3. Open each **Ask AI** node and choose your Anthropic Header Auth credential under Authentication. In workflow 14, do the same on **Ask Claude (web search)**, and pick the Perplexity and OpenAI credentials on **Ask Perplexity** and **Ask OpenAI** if you switch those engines on.
4. Open each Google Sheets node and choose your Google credential.
5. Save.

## 6. Test it

- **Scheduled workflows (01, 04, 07, 10, 12, 14, 15, 16):** click **Test workflow**. Workflows 04, 07, 10, 12, 14, 15 and 16 use the pinned sample data until you unpin the sheet node (right-click the node > Unpin).
- **Form workflows (02, 03, 05, 08, 09, 11, 13):** click **Test workflow**, then fill in the form that opens. Workflow 13 has a sample submission pinned, so it runs without the form. Workflows 11 and 13 also run every hour on their queue tabs (`SEO queue` and `Founder prompts`), which workflow 14 fills.
- **Webhook workflow (06):** click **Test workflow**. It runs on the pinned sample message.

### Testing 13 Personal brand voice engine

1. Pick your Anthropic credential on all four **Ask AI** nodes and your Google credential on **Save drafts to Google Sheet**.
2. Click **Test workflow**. It runs on the pinned voice note for the fictional Sample Leader.
3. Check **Split into drafts**: you should see one item per idea and platform.
4. Check **Ready for approval?**: drafts that failed a rule or scored under 7 go down the fix branch once.
5. Look for one digest in Slack or Discord and new rows in `Personal brand drafts`, all marked Waiting for approval.
6. To use your own leader, add them under `leaders` in Settings, unpin the form node (right-click > Unpin) and submit the form.

### Testing 14 AI visibility tracker

1. Pick your Anthropic credential on **Ask Claude (web search)** and **Ask AI: summary**, and your Google credential on the three sheet nodes.
2. Leave Perplexity and OpenAI switched off for the first run. Click **Test workflow**. It compares against last week's sample rows pinned on **Read visibility log**.
3. Check **Analyze answers**: one row per answer and tracked name, with mentioned, position, competitors and cited URLs.
4. Check **Compare with last week**: the mention rate per name and engine, and the change against 2026-11-23.
5. Look for the digest in Slack or Discord and new rows in `AI visibility log` and `AI visibility summary`.
6. To switch on Perplexity or OpenAI, set `enabled: true` under `engines` in Settings and pick that engine's credential.
7. Before the first real week, edit `tracked`, `competitors` and `prompts`, then unpin **Read visibility log** so it reads your real log.

Check the output on each node, then look in your Slack or Discord channel and the Google Sheet.


### Testing 15 Approved post publisher

1. Leave `dry_run` set to true in Settings. Click **Test workflow**. It runs on the pinned sample rows and posts nothing.
2. Check **Pick approved posts**: 3 posts ready and 3 held back (one too long for X, one with [NEEDS INPUT], one for Instagram). Rows still in review, the unconnected "Company LinkedIn" account and the other leader's post are ignored.
3. Look for the dry run digest in Slack or Discord.
4. To go live: connect X and LinkedIn, pick your profile on **Post to LinkedIn**, edit `calendar.accounts` and `personal_brand.leaders`, unpin both sheet nodes, then set `dry_run` to false.
5. Mark one real row as Approved and run it once by hand. Check the post and the new status and link in the sheet before you turn the workflow on.
### Testing the hand-offs between workflows

1. **01 to 04 to 15:** run 01. Three new rows appear in the `Calendar` tab with status Brief, dated from tomorrow. Run 04 the day before a brief's date to draft it, mark the draft Approved, then run 15 (dry run first).
2. **14 to 11 and 13:** run 14. New rows appear in `SEO queue` (status Queued) and `Founder prompts` (status Waiting for the leader). Run 11 from its **Every hour** trigger to turn the oldest queued keyword into a brief. For 13, write an answer in a Founder prompts row's `source_text`, set its status to Ready, then run 13 from **Every hour**.
3. **16 to 12:** run 16. It is set to the sample week, so its pinned rows add 16 numbers to the `KPI log`. Clear `week_start` in its Settings before you turn it on, then run 12.

## 7. Turn it on

Toggle the workflow to **Active**. Schedules start running and forms get a permanent production URL that you can share with your team.

## Using a different AI model

The model is set once, by `anthropic_model` in 00 Shared settings. To use another provider, swap the URL, headers and body in the **Ask AI** HTTP Request node and update the **Read AI reply** node to read that provider's response format.

## Troubleshooting

- **401 or 403 on Ask AI**: the Header Auth name must be exactly `x-api-key`.
- **Google Sheets says the sheet was not found**: the tab name must match exactly, including capital letters and spaces.
- **Nothing posts to Slack or Discord**: check the webhook URL in 00 Notify, that `notify_platform` matches it, and that the workflow's Slack or Discord node has `00 Notify` picked.
- **A row says "Could not read the AI reply"**: the model returned something that wasn't valid JSON. Run it again. If it keeps happening, raise `max_tokens` in the Build request node.
