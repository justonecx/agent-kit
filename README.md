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

`justonecx-plan`, `-integrate`, `-tours`, `-announce`, `-surveys`, `-support`, `-ai-agent` and `-doctor`. They cover planning, installing the SDK, product tours, announcements and What's new entries, surveys, the chat inbox, analytics and roadmap, setting up the AI agent, and finding out why something does not show.

## Not here

No token or key is in this repository, and none should be added. This repository is a mirror: it is generated from the JustOneCX source, so send changes as an issue rather than a pull request.

Licence: MIT.
