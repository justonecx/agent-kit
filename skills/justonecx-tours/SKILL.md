---
name: justonecx-tours
description: Build a JustOneCX product tour for a feature in this codebase - find the flow in the code, add data-jcx anchors, save a draft tour, validate it, preview it on the running app. Use when the user asks for a product tour, tour, onboarding guide or "show users how X works".
---

# Product tours with JustOneCX

Needs the `justonecx` MCP server (tools `settings`, `get_content`, `save_content`, `publish_content` (type tour), `validate_tour`, `get_tour_preview_link`). If it isn't connected, tell the person to connect it (see https://docs.justonecx.com/ai/mcp) and stop.

## 0. Understand the product first

Use this when the request is vague ("add a tour", "onboard users"). Skip it when the person names one flow.

- Read the route table and the main nav.
- Find the first-run and empty-state screens.
- Find the activation action: first project, first invite, first integration.
- Read recent features: `git log --since=60.days --oneline`.
- Call `get_content` (type tour, announcement or survey) to avoid duplicates.
- Propose a ranked list of 3-6 opportunities. For each: name, page, why it matters, type (tour / checklist / survey / announcement).
- **Ask the person which to build.** Never build all of them unasked. For the full engagement plan across all content types, use the `justonecx-plan` skill.

## 1. Find the flow in the code

- Locate the route/page and the components of the feature (search route definitions, page names, button labels from the person's request).
- List the 3–7 moments a new user must notice, in order: where they start, the key control, the decision, the confirmation. Fewer steps beat more.
- Note the URL path where the tour should start (e.g. `/settings/export`).

## 2. Add anchors

- On each element a step points at, add `data-jcx="<area>-<element>"`, kebab-case: `data-jcx="export-format-select"`. Put it on the stable element the user sees, not a wrapper that changes.
- Repeated elements (list rows): include a stable id, `data-jcx="invoice-row-${invoice.id}"`, and point the step at the first one only if it always exists.
- Make sure anchors survive the production build: search the build config for `react-remove-properties`, `removeAttributes` or similar `data-*` stripping. If found, tell the person and add `data-jcx` to the keep list.
- Keep the change small and readable; it's a normal code change the person will review.

## 3. Save the draft

- `get_content` (type tour) with your key first. If it exists, read `version` and update with `expectedVersion`.
- `save_content` (type tour, the fields below go in `fields`):
  ```json
  {
    "key": "export-flow",
    "tour": {
      "name": "Export your data",
      "targeting": { "pages": { "include": [{ "operator": "startsWith", "value": "/settings/export" }], "exclude": [] } },
      "steps": [
        { "id": "welcome", "type": "modal", "title": "Export your data", "body": "Two quick steps and your file is on its way.", "ctaLabel": "Show me" },
        { "id": "pick-format", "type": "tooltip", "target": "[data-jcx=\"export-format-select\"]", "title": "Pick a format", "body": "CSV for spreadsheets, JSON for developers.", "arrowPosition": "bottom" },
        { "id": "run-export", "type": "tooltip", "target": "[data-jcx=\"export-run-button\"]", "title": "Start the export", "body": "We email you a link when it's ready.", "arrowPosition": "top" }
      ]
    }
  }
  ```
- Step copy: short title (≤ 6 words), body one sentence, in the user's words. Say what it does for them, not what the code does. Step types: `tooltip` (needs `target`), `modal` (centered, optional target), `banner`, `checklist`, `end`.
### Placement

`arrowPosition` is the side of the target where the popover sits: `bottom` = below it, `top` = above, `left`/`right` = beside. Choose the side with the most free space.

- Find the element's region in the component tree: header or top nav → `bottom`; left sidebar → `right`; right panel → `left`; footer, fixed bottom bar or a button low on the page → `top`.
- If Playwright is available, read the element's `boundingBox()` against the viewport and pick the roomier side.
- If the position depends on screen size or state, or you can't tell, **ask the person** (one short question with your recommended side) before saving.
- Use a `modal` step (centered, no target) for the welcome and finish steps.
- The player flips a popover to the opposite side when the requested one has no room, but don't rely on it: pick well.

### Match the app's look

- Call `settings` (area theme, action get) for the workspace theme (primary colour, tokens, named styles).
- Read the app's own design tokens: `tailwind.config.*`, CSS variables in the global stylesheet, the theme provider.
- When the person asked for on-brand design, or the workspace theme differs from the app's colours, set `containerStyle` (`backgroundColor`, `textColor`, `border.radius`), `accentColor` (tooltip, banner) and `headerColor` (modal, end) from the app's tokens. Tell the person which colours you used.
- For a workspace-wide change use `settings` area `theme` (Brand Kit: `get` first, then `update` with `confirm`; it applies to all live content at once, so show the person what changes). For a reusable named look, `settings` area `styles` (get, create, update, delete) makes it once and a step picks it with `styleId` (not checklist steps). Never write raw CSS into content.

- Who sees it (the tour's Settings tab, Targeting section, in the dashboard): `targeting.pages` as above (operators `equals`, `startsWith`, `contains`, `matchesPattern` with `*`/`**`, `regex`; `exclude` for pages it must not show on), and `targeting.audience.includeSegments` / `excludeSegments` with ids from `segments` (action list). Leave targeting out (everyone, every page) unless the person says otherwise.

## 4. Check it

- `validate_tour` with the key and 2–3 `sampleUrls` (one that should match, one that shouldn't). Fix every `brittle` selector; prefer `[data-jcx=…]`.
- If Playwright is available (`npx playwright --version`) and the app runs locally: open each step's page, confirm each `[data-jcx=…]` exists once and is visible. The flow is usually behind a login: reuse the repo's Playwright auth setup (`storageState`, seeded test user). If there is none, open a headed browser and ask the person to sign in once. Never ask for, write or commit real credentials.

## 5. Preview, then hand over

- Templates: `get_content` (type `tour`, include `["templates"]`) lists them; `save_content` with `fromTemplateId` and `fields.name` starts a draft from one, and `saveAsTemplate` saves a tour as a private template (both need `confirm: true` and live access).
- The preview opens on an allowed origin. For local testing, the origin (e.g. `http://localhost:3000`) must be allowed: `workspace_status` tells you; `settings` (area allowed_origins, action update) needs owner + "Make changes live", otherwise give the person the link from `where_to`.
- `get_tour_preview_link` with `origin`. Send the person the link and the list of steps. The link plays the draft for 24 hours.
- Publishing: only after they say yes. With a live connection, `publish_content` (type tour) with the `version` you last read. Otherwise give them the tour's `dashboardUrl` and ask them to click Publish.
- To start it from code (a "Show me how" button): `startTour("export-flow")` from `@justonecx/sdk`.

{{SHARED_RULES}}
