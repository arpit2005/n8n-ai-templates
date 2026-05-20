# n8n-ai-templates

5 production-ready [n8n](https://n8n.io/) workflows for common AI/automation patterns.
Import the JSON, plug in your credentials, run.

## Workflows

| # | Workflow | Trigger | What it does |
|---|---|---|---|
| 1 | [`lead-capture-to-slack-and-sheets`](./workflows/01-lead-capture-to-slack-and-sheets.json) | Webhook | Form submission → Google Sheets row + Slack notification + auto-reply email |
| 2 | [`doc-summarize-with-claude`](./workflows/02-doc-summarize-with-claude.json) | Webhook | PDF/text URL → Claude Sonnet summary → POST result back to callback URL |
| 3 | [`slack-message-to-notion-page`](./workflows/03-slack-message-to-notion-page.json) | Slack Trigger | Saved Slack messages (bookmark) → enriched Notion page with metadata |
| 4 | [`scheduled-web-scrape-to-sheet`](./workflows/04-scheduled-web-scrape-to-sheet.json) | Cron (daily 9am) | Scrape URL list → extract via Claude → append to Google Sheet with dedup |
| 5 | [`email-classifier-with-claude`](./workflows/05-email-classifier-with-claude.json) | IMAP poll | New email → Claude classifies (priority, intent) → Gmail label + Slack alert if urgent |

## How to use

1. Self-host n8n or use [n8n.cloud](https://n8n.cloud) (free tier works).
2. Workflows → **Import from File** → pick a `.json` from `workflows/`.
3. Open each node, add your credentials (Slack OAuth, Anthropic API key, Google Sheets OAuth, Notion integration token, IMAP/Gmail OAuth — depending on the workflow).
4. Switch the workflow to **Active** in the top-right.

## Credentials needed (by workflow)

| Workflow | Credentials |
|---|---|
| 01 | Google Sheets OAuth2, Slack OAuth2, SMTP (e.g. SendGrid) |
| 02 | Anthropic API |
| 03 | Slack OAuth2, Notion API |
| 04 | Anthropic API, Google Sheets OAuth2 |
| 05 | IMAP, Gmail OAuth2, Anthropic API, Slack OAuth2 |

## n8n version

Built and tested against n8n `1.50.0+`. Earlier versions may need node version downgrades on the Anthropic node.

## Design notes

**Why these 5 and not 50?** These are the patterns I rebuild every other client project. They're not flashy — they're the connective tissue. Lead capture, doc summarization, message routing, scheduled enrichment, inbox triage. Get these right and 80% of "AI automation" client requests are covered.

**Why JSON, not screenshots?** n8n's `Import from File` round-trips perfectly. No copy-paste node setup, no broken expressions.

**Why no LangChain nodes?** n8n's native HTTP Request node hitting `api.anthropic.com/v1/messages` is more debuggable than the LangChain abstractions. Less magic, easier to extend.

## License

MIT. Use freely, fork freely, customize for clients without attribution.
