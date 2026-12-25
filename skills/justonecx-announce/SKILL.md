---
name: justonecx-announce
description: Tell users about a new feature with JustOneCX - an in-app announcement and/or a What's new (changelog) entry, written from a git diff, PR or release notes. Use when the user asks to announce a feature, write release notes for users, or add a changelog entry.
---

# Announcements and What's new entries

Tools: `save_content`, `get_content`, `publish_content` (type announcement or changelog), `segments` (action list).

## From a change to user-facing words

1. Read the diff, PR or notes. Keep only what users can now do or see. Drop refactors, internal tooling and anything security-related.
2. Write for the user: a title of a few words ("Dark mode is here"), one or two sentences on what changed and where to find it. No ticket ids, branch names, internal URLs, customer names or people.
3. Changelog entry (`save_content`, type changelog): `title`, `body` (Markdown allowed), `category` (`feature`, `improvement`, `fix`). Key like `release-2026-10-dark-mode`.
4. Announcement (`save_content`, type announcement): `title`, `body`, `placement` (`banner` for small news, `modal` for big launches, `slideout`/`popover` in between), optional `cta` with a link to the feature. For a `modal`, set `modalPlacement.position` (3x3 grid): `center` for launches; `rightBottom` or `leftBottom` for a quieter card, never over the chat launcher (bottom-right). Match the app's look with `containerStyle`, `accentColor` and `headerColor` from `settings (area theme)` and the app's design tokens (see `justonecx-tours`). For a named look ("Flash Sale", "Holiday"), create it with `settings` area `styles` (action create, then `styleId` in `save_content`). When placement is unclear, ask one short question with your recommended default. Target a user group only if asked (`targeting: { "audience": { "includeSegments": ["<segment id>"] } }` from `segments` (action list)).
5. Show the person both texts. Publish only after a yes (live connection) or hand over the `dashboardUrl`.

Editing something already live changes what users see right away, so it needs "Make changes live"; with a drafts connection, suggest a new draft or the dashboard.

{{SHARED_RULES}}
