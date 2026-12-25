---
name: justonecx-doctor
description: Find out why JustOneCX content doesn't show (tour, announcement, survey, chat) and fix it or point to the right dashboard page. Use when the user says a tour/announcement/survey/widget doesn't appear, "JustOneCX isn't working" or "nothing shows up".
---

# Why doesn't it show?

Go through these in order and stop at the first failing one. Fix it, or give the person the exact link and steps.

1. `workspace_status`:
   - Subscription required → billing link. Nothing works before checkout.
   - SDK never reported in → `init()` isn't running. Check it runs in the browser, after mount, with `publicKey` and `apiUrl`. Check the browser console for `[JustOneCX]` messages (CSP `connect-src`, ad blockers, wrong `apiUrl`).
   - Allowed origins → the page's exact origin (scheme + host + port) must be in the list. `settings` (area allowed_origins, action update) (owner, live) or `where_to "allowed origins"`.
2. Is it live? `get_content` with the type and key: `live` must be true. A tour with `hasUnpublishedChanges` shows the old steps until published.
3. Is this page targeted? `validate_tour` with the page's full URL in `sampleUrls`. Announcements/surveys: compare `targeting` and the user's group (`segments` (action list)).
4. Did this user already see it? Tours don't replay after completion (except through a launcher or `startTour(key)`); announcements and surveys respect frequency caps (`settings` area `frequency`). Test in a private window.
5. Tour steps not found: `validate_tour` for fragile selectors; confirm the `[data-jcx=…]` anchors exist on the page in production (some builds strip `data-*` attributes).
5b. One person sees nothing or is stuck: `customers` (action search, then activity). A tour that replays or never starts for them: `customers` action `reset_tour_progress` (confirm). Identified users show as unverified: `customers` action `verify_hash` with the `userId` and the hash your server made (use the Secret key, not the Public key). If many users show unverified, follow step 5 of the integrate skill: check the server signs `String(user.id)` with the Secret key and the site passes `{ userHash }` before Require is on.
5c. An event never fires or a segment or trigger matches nobody: `events` (action list, filter by `eventName`) shows whether it arrived, from which source and with which properties; `analytics` `event_names` lists every name seen in 30 days.
6. Chat widget: `settings` area `chat` (is it enabled?), `business_hours` and `widget_priority` (another widget may sit on top). Chat can also be off for this plan: `where_to "chat settings"`.
7. The page looks broken after a brand change: `settings` area `custom_css` (`get`) shows raw CSS that may hide or restyle elements; `update` with the previous CSS or `{css: null}` restores it (confirm first).

{{SHARED_RULES}}
