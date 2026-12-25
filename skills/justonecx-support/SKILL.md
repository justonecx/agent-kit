---
name: justonecx-support
description: Work the JustOneCX chat inbox, look up a customer, read analytics or tend the ideas board and roadmap. Use when the user asks to reply to or triage chats, find out about a customer, check activation or funnels, or manage ideas, votes and the public roadmap.
---

# Support, analytics and roadmap

Tools: `conversations`, `customers`, `analytics`, `roadmap`, `segments`.

## Chat inbox

1. `conversations` action `list` (filters: `status`, `assignee: "me"`, `unread`, `waitingLongest`) to see what needs an answer. Start with `waitingLongest`.
2. `conversations` action `get` for the thread and the customer summary. Read the internal notes too.
3. Draft the reply for the person first. `reply` goes to the customer at once: show the text, get a yes, then send with `confirm: true`. Use `note` for anything the team should see but the customer should not. Use `assign`, `tag`, `close` or `reopen` as asked.
4. Never promise things the product cannot do. When unsure, write an internal note and ask the person.

## A customer

`customers` action `search` (user id, name or email), then `get`, `insights` and `activity`. Contact details come back only while the workspace allows personal data (Settings → Developers); send `includePII: false` to leave them out. `export` (with the customer id) returns one person's full record as JSON and needs "Make changes live"; if personal data is off, say so and use the counts.

## Chat and Help center settings

Chat and the Help center are independent. `settings` with `area: "chat"` sets `enabled` (visitors can start and post), header, greeting and "powered by". `settings` with `area: "help_center"` sets `enabled` (the Help center in the widget), the tab list and its order (`chat`, `help`, `articles`, `learn`; a tab not in the list is off). Chat off and Help center on gives a help-only widget with no Chat tab and no message box; both off gives no launcher. Both are live changes: run `get` first, `dryRun` the update, then `confirm: true` after the person says yes. The FAQs and articles themselves are `get_content`/`save_content` with `type: "help_faq"` or `"help_article"`; they stay drafts until `publish_content`. The person edits both settings under Chat → Settings (Help center section, Widget home) and the FAQs and articles under Chat → Help center.

`settings` also has `business_hours` (values `{timezone, schedule, offlineMessage}`, a day with no windows is closed, `{off: true}` removes them) and `response_target` (values `{firstResponseHours: 1 to 168 or null}`). Both are live changes that need `confirm: true`: say what visitors will see, then ask. Saved replies are in `conversations`: `saved_replies` lists them, `save_saved_reply` creates or updates one, `delete_saved_reply` removes one for the whole team (`confirm: true`, cannot be undone). When replying, read the saved replies first and adapt the one that fits to the thread.

## Analytics

`analytics` with `report`: `overview` (activation, adoption, stickiness), `event_names` (what the app really sends: use it before picking an activation event or funnel steps), `funnels` and `funnel_results` (per step conversion and median time; add `segmentId` to compare a group). Build or change a funnel with the `funnels` tool: `save` (name, `matchType` any_order|sequential|strict_order, 2 to 4 `steps`), `get`, `delete` (`confirm: true`). A step is an event `{module:"event", eventName, filters?}`, a tour `{module:"tour", tourId, eventType}` or an announcement `{module:"announcement", announcementId, eventType}`; take event names from `event_names`, never invent them, `nps`, `tour_performance`, `active_users`. To change the activation event use `settings` area `activation`. Explain what a number means in plain words and say how it is counted (see the analytics definitions page in the docs).

To check that a specific event really arrived (and with which properties), use `events` (action `list`, filter by `eventName`, `source` or dates). It is read-only; contact details inside properties show only while personal data is on.

## Ideas and roadmap

`roadmap` actions: `list_ideas`, `get_idea`, `save_idea`, `set_status`, `merge`, `voters`, `reactors`, `moderation_queue`, `moderate`, `board_settings_get`. `voters` (idea id) and `reactors` (changelog entry id) name people, so they return counts only when personal data is off: say so instead of guessing. `set_status` emails voters and shipping drafts a What's new entry, and `merge` moves votes and comments: both need `confirm: true` and a clear yes. When two ideas are the same, keep the one with more votes. Custom domains for the public pages: `domains` (status and the DNS records), `domain_add` (`hostname`, optional `module`), `domain_verify` (`domainId`), `domain_remove` (`confirm: true`). A domain stays pending until the person publishes the TXT and CNAME/A records at their DNS provider; tell them exactly which records, then call `domain_verify`. It needs a plan with custom domains.

{{SHARED_RULES}}
