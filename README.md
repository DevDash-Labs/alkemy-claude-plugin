# alkemy plugin for Claude

This repository is a Claude plugin marketplace with one plugin: `alkemyos`.

alkemy keeps your Key Accounts, your professional network, your GridIQ research grids and your outreach in one place. The plugin connects Claude to your alkemy workspace and adds tested workflows: meeting briefs, saved calls, account reviews, warm intros, research and outreach.

## Install

In Claude Code:

```
/plugin marketplace add DevDash-Labs/alkemy-claude-plugin
/plugin install alkemyos@alkemyos
```

Then connect alkemy and sign in with your alkemy account. See [alkemy/README.md](alkemy/README.md) for what the plugin can do.

## Use the skills with other tools

Copy the folders in [alkemy/skills](alkemy/skills) to one of the locations below. Add the [alkemy connector](https://alkemyos.com/docs/mcp-connector) in that tool.

| Tool | Project folder | Personal folder |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills) | `.agents/skills/` | `~/.agents/skills/` |
| [Cursor](https://cursor.com/docs/skills) | `.agents/skills/` or `.cursor/skills/` | `~/.agents/skills/` |
| [VS Code (GitHub Copilot)](https://code.visualstudio.com/docs/agent-customization/agent-skills) | `.github/skills/` or `.agents/skills/` | `~/.copilot/skills/` |

## Support

- Help: founders@alkemyos.com
- Privacy questions: privacy@alkemyos.com
- Privacy policy: https://alkemyos.com/docs/privacy-policy
- Terms: https://alkemyos.com/docs/terms
