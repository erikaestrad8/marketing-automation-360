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
| Anthropic API key | **Header Auth** | Name: `x-api-key`. Value: your key from console.anthropic.com | Every **Ask Claude** node |
| Google Sheets | **Google Sheets OAuth2 API** | Sign in with Google | Every Google Sheets node |
| Gmail | **Gmail OAuth2** | Sign in with Google | Only workflow 09 |

Slack and Discord don't need a credential. Each workflow posts to an incoming webhook URL that you paste into its Settings node:

- **Slack**: create an app at api.slack.com/apps, turn on Incoming Webhooks and add one for your channel.
- **Discord**: open the channel settings, then Integrations > Webhooks > New Webhook > Copy URL.

## 3. Make the Google Sheet

1. Upload `templates/marketing-automation-360-sheet.xlsx` to Google Drive.
2. Open it, then go to **File > Save as Google Sheets**.
3. Copy the URL of the new Google Sheet. You'll paste it into each workflow's Settings node.

The file has every tab the workflows read from or write to, with the right headers. Input tabs (Calendar, KOL tracker, Media list, Ad performance, KPI log) include sample rows. Single tabs are also in `templates/` as CSV files.

## 4. Import a workflow

1. In n8n, create a new workflow.
2. Open the menu (three dots, top right) and choose **Import from File**.
3. Pick the `workflow.json` file from the workflow's folder.

## 5. Connect it

1. Open the **Settings** node. Paste your `notify_webhook_url` and `sheet_url`, set `notify_platform` to `slack` or `discord`, then edit the brand and workflow settings.
2. Open each **Ask Claude** node and choose your Anthropic Header Auth credential under Authentication.
3. Open each Google Sheets node and choose your Google credential.
4. Save.

## 6. Test it

- **Scheduled workflows (01, 04, 07, 10, 12):** click **Test workflow**. Workflows 04, 07, 10 and 12 use the pinned sample data until you unpin the sheet node (right-click the node > Unpin).
- **Form workflows (02, 03, 05, 08, 09, 11):** click **Test workflow**, then fill in the form that opens.
- **Webhook workflow (06):** click **Test workflow**. It runs on the pinned sample message.

Check the output on each node, then look in your Slack or Discord channel and the Google Sheet.

## 7. Turn it on

Toggle the workflow to **Active**. Schedules start running and forms get a permanent production URL that you can share with your team.

## Using a different AI model

The model is set by `anthropic_model` in each Settings node. To use another provider, swap the URL, headers and body in the **Ask Claude** HTTP Request node and update the **Read AI reply** node to read that provider's response format.

## Troubleshooting

- **401 or 403 on Ask Claude**: the Header Auth name must be exactly `x-api-key`.
- **Google Sheets says the sheet was not found**: the tab name must match exactly, including capital letters and spaces.
- **Nothing posts to Slack or Discord**: check the webhook URL in Settings and that `notify_platform` matches it.
- **A row says "Could not read the AI reply"**: the model returned something that wasn't valid JSON. Run it again. If it keeps happening, raise `max_tokens` in the Build request node.
