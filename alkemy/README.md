# alkemy for Claude

DevDash Labs operates [alkemy](https://alkemyos.com) for sales teams. This plugin connects Claude to your Key Accounts, professional network, GridIQ research grids and outreach.

## What you can do

- Get a brief before a meeting: issues, people, signals and warm introductions.
- Paste call notes or a transcript to save the meeting, action items, people and burning issues.
- Read your GridIQ grids and their research results.
- Send LinkedIn messages, connection requests, InMails and emails from your own accounts. You approve the exact text of every send first.
- Review what changed across your accounts this week, and what you owe them.
- Find a warm introduction into a company through your network.
- Build a researched grid of companies or people, and run email outreach to them.
- Speak quick notes after a meeting, and alkemy files them as signals, issues and tasks.

## Install and connect

You need an alkemy account with access to a workspace. In Claude Code, run these commands.

```
/plugin marketplace add DevDash-Labs/alkemy-claude-plugin
/plugin install alkemyos@alkemyos
```

Open `/mcp` in Claude Code or **Connectors** in Claude. Select alkemy and sign in. Choose a workspace and grant only the permissions you need. You can read records without granting permission to write or send.

## Try these requests

- “What changed across my Key Accounts this week?”
- “Which action items do I owe my accounts?”
- “List my GridIQ grids.”

## Data and permissions

The skills use one [alkemy connector](https://alkemyos.com/docs/mcp-connector) at `https://api.alkemyos.com/api/mcp`. They run no local hooks. They do not call other services directly.

- Claude sends the connector the inputs for the task you request. Results can include names, email addresses, call notes, messages and research.
- When you save a call, alkemy stores the text and related records in your workspace. Workspace permissions control who can read them.
- Research and drafting can send relevant inputs to search, enrichment and AI providers, including Anthropic, OpenAI and Google.
- For outreach, alkemy can use Gmail, Outlook or LinkedIn through Unipile, or Gmail directly. These services receive the recipient and message details. alkemy stores message content and delivery results.

alkemy generally keeps workspace content while your account remains active. It deletes or de-identifies that content within 90 days after account closure or subscription end. See the [privacy policy](https://alkemyos.com/docs/privacy-policy) for exceptions, other retention periods, service providers and deletion requests.

## Usage and billing

Ask "how many credits do I have left?" or run `/alkemy:usage` to see your balance and what you spent. If your workspace cannot pay for a step, alkemy says so before the step starts, with a link to billing. Plans and prices: https://alkemyos.com/pricing

## Safety

Review each message in full before you approve it in Claude or on the alkemy approval page. Each plan runs once. A grid plan can include follow-up emails. Your daily limits also apply to grids.

The skills ask for confirmation before replacing your imported network, deleting rows or posts, or resuming LinkedIn steps. These instructions do not force a separate Claude Code prompt. To import LinkedIn connections, upload your export in alkemy. This replaces the previous import.

## Troubleshooting

- If sign-in expires, start again from Claude. Use the account that belongs to your workspace.
- If a tool is missing, check **Settings → Connectors** in alkemy. Reconnect to change permissions.
- If the approval form does not appear, use the approval link from alkemy. Check the plan status before you retry.

## Support

- Help: founders@alkemyos.com
- Privacy questions: privacy@alkemyos.com
- Privacy policy: https://alkemyos.com/docs/privacy-policy
- Terms: https://alkemyos.com/docs/terms
