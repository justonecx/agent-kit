---
name: justonecx-surveys
description: Ask users a question at the right moment with JustOneCX - NPS, CSAT, CES or open feedback surveys, triggered where the moment happens in this app's code. Use when the user wants to measure satisfaction, ask how easy something was, or collect feedback in the app.
---

# Surveys at the right moment

Tools: `settings`, `save_content`, `get_content`, `publish_content` (type survey), `segments` (action list).

1. Pick the type: `nps` (would you recommend us; for overall loyalty), `csat` (how satisfied with X; right after X), `ces` (how easy was X; right after a task), `feedback` (open text).
2. Find the moment in the code: the success callback of the task (export finished, onboarding completed, first project created). Make sure an event is tracked there: `track("onboarding_completed")` from `@justonecx/sdk`; add it if it's missing.
3. `save_content` (type survey) with a key, `name`, `type` and `"trigger": { "mode": "event", "eventName": "onboarding_completed" }`. Other triggers: `{ "mode": "pageLoad", "delaySeconds": 5 }`, `{ "mode": "day", "day": 7 }` (days since first seen), `{ "mode": "scroll", "percent": 60 }`. The type can't change later; for a different type, save a new survey under a new key.
4. Keep one question; at most one follow-up. Ask each user once (`"frequency": { "mode": "once", "repeatDays": 30, "throttle": false }`) unless the person wants a recurring pulse (`"mode": "repeat"`).
5. Results: `get_content` (type survey) with `include: ["stats"]` gives counts, rates and score breakdowns, never individual answers. For answers, send the person to the dashboard.
6. Publish only after a yes, or hand over the `dashboardUrl`.

## Where it appears

Set `placement` in the `fields` of `save_content` (type survey):

- `slideout` (default, bottom-right card): right after a task.
- `modal`: only for NPS or a high-value one-time ask.
- `banner`: a low-priority ask that is always dismissible.
- Avoid the chat launcher's corner: chat sits bottom-right. If chat is on and you want a slideout, ask the person.
- Match the app's look with `containerStyle`, using `settings` (area theme) and the app's design tokens, same rule as in `justonecx-tours`.
- When placement or audience is unclear, ask one short question with your recommended default.

{{SHARED_RULES}}
