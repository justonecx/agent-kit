# JustOneCX agent kit

Skills, a Claude Code plugin and Codex and Cursor setups that let your AI coding assistant set up [JustOneCX](https://justonecx.com) (product tours, announcements, surveys, chat and analytics) through its remote MCP server.

You sign in once in the browser. The assistant creates drafts and a preview link. Nothing goes live without your yes. The assistant never sees your Secret key: you set `JUSTONECX_SECRET_KEY` in your own server environment.

Docs: https://docs.justonecx.com/ai/mcp

## Claude Code

```
/plugin marketplace add justonecx/agent-kit
/plugin install justonecx@justonecx
```

Then ask: "Add a product tour for the export screen." Without the plugin you can connect the server directly:

```
claude mcp add --transport http justonecx https://api.justonecx.com/mcp
```

## Codex

Append `codex/config.toml` to `~/.codex/config.toml`, run `codex mcp login justonecx`, and add `codex/AGENTS.md` to your repo's AGENTS.md.

## Cursor

Copy `cursor/mcp.json` to `.cursor/mcp.json` and `cursor/justonecx.mdc` to `.cursor/rules/`.

## What is in the skills

| Skill | Job |
|---|---|
| [justonecx-integrate](skills/justonecx-integrate/SKILL.md) | Install and connect the SDK, identify users, check that it works |
| [justonecx-plan](skills/justonecx-plan/SKILL.md) | Study the product and propose what to build |
| [justonecx-tours](skills/justonecx-tours/SKILL.md) | Product tours and checklists |
| [justonecx-announce](skills/justonecx-announce/SKILL.md) | Announcements and What's new entries |
| [justonecx-surveys](skills/justonecx-surveys/SKILL.md) | NPS, CSAT, CES and feedback surveys |
| [justonecx-ai-agent](skills/justonecx-ai-agent/SKILL.md) | The free AI agent that answers chat visitors |
| [justonecx-support](skills/justonecx-support/SKILL.md) | Chat inbox, customers, analytics, ideas and roadmap |
| [justonecx-doctor](skills/justonecx-doctor/SKILL.md) | Find out why something does not show |

Every skill first checks that your app uses the newest JustOneCX SDK.

## Not here

No token or key is in this repository, and none should be added. This repository is a mirror: it is generated from the JustOneCX source, so send changes as an issue rather than a pull request.

Licence: MIT.
