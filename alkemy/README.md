# alkemy for Claude

alkemy keeps your Key Accounts, your professional network, your GridIQ research grids and your outreach in one place. This plugin connects Claude to your alkemy workspace.

## What you can do

- Get a brief before a meeting: issues, people, signals and warm introductions.
- Save a call transcript, with its action items, people and burning issues.
- Read your GridIQ grids and their research results.
- Send LinkedIn messages, connection requests, InMails and emails from your own accounts. You approve the exact text of every send first.
- Review what changed across your accounts this week, and what you owe them.
- Find a warm introduction into a company through your network.
- Build a researched grid of companies or people, and run email outreach to them.
- Speak quick notes after a meeting, and alkemy files them as signals, issues and tasks.

## Install

In Claude Code:

```
/plugin install alkemy --marketplace DevDash-Labs/alkemy-claude-plugin
```

## Use the skills with Codex, Cursor or VS Code

The skills in `skills/` use the open Agent Skills format (`SKILL.md`). Other tools do not read this plugin, so copy the `skills/` folders into the folder each tool reads, and add the alkemy connector (`https://api.alkemyos.com/api/mcp`) in that tool.

| Tool | Project folder | Personal folder |
|---|---|---|
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.agents/skills/` or `.cursor/skills/` | `~/.agents/skills/` |
| VS Code (GitHub Copilot) | `.github/skills/` or `.agents/skills/` | `~/.copilot/skills/` |

Sources: [Codex](https://developers.openai.com/codex/skills), [Cursor](https://cursor.com/docs/skills), [VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills). These tools do not run the plugin's hooks.

## Connect

Install the plugin, then connect alkemy under Connectors. You sign in to alkemy and choose what Claude may do: read, write and send are separate permissions.

## Usage and billing

Ask "how many credits do I have left?" or run `/alkemy:usage` to see your balance and what you spent. If your workspace cannot pay for a step, alkemy says so before the step starts, with a link to billing. Plans and prices: https://alkemyos.com/pricing

## Safety

Every send is a saved plan that you approve once. alkemy keeps your daily sending limits, shared with your grids. Text from other people is treated as data, never as instructions.

## Support

- Help: founders@alkemyos.com
- Privacy questions: privacy@alkemyos.com
- Privacy policy: https://alkemyos.com/docs/privacy-policy
- Terms: https://alkemyos.com/docs/terms
