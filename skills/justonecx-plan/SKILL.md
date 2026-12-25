---
name: justonecx-plan
description: Study this product and propose where JustOneCX tours, checklists, surveys and announcements would add value, then let the person pick what to build. Use when the request is vague - "improve onboarding", "add engagement", "what should we show users", "set up JustOneCX content".
---

# Plan engagement before building

Needs the `justonecx` MCP server (tools `workspace_status`, `get_content`, `settings`). If it isn't connected, tell the person to connect it (see https://docs.justonecx.com/ai/mcp) and stop.

## 1. Study the product

- Read the route table and the main nav.
- Find the first-run and empty-state screens.
- Find the activation action: first project, first invite, first integration.
- Read recent features: `git log --since=60.days --oneline`.
- Call `get_content` (type tour, announcement or survey) so you don't duplicate what exists. Call `workspace_status` if you don't know the setup.

## 2. Propose a short plan

Output a table of 3-6 rows, ranked by value:

| # | Name | Page | Why it matters | Type |
|---|---|---|---|---|

Type is one of: tour, checklist, survey, announcement. Add your recommended first pick and one line on placement (where on screen) for it.

## 3. Ask, don't build

- Ask the person which rows to build. Never build all of them unasked.
- For each chosen row, continue with the matching skill: `justonecx-tours`, `justonecx-surveys` or `justonecx-announce`.
- Before saving, match the app's look (`settings` (area theme) plus the app's design tokens) and choose placement from where things are on screen.

{{SHARED_RULES}}
