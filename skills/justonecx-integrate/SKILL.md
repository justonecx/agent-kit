---
name: justonecx-integrate
description: Install and connect the JustOneCX SDK in this app (product tours, announcements, surveys, chat, roadmap) and check it works. Use when the user asks to install or set up JustOneCX, identify signed-in users, add the chat widget, or "make JustOneCX work".
---

# Install and connect JustOneCX

Works best with the `justonecx` MCP server connected (tools `workspace_status`, `get_install_info`, `settings`, `events`, `where_to`). Without it, use https://docs.justonecx.com/llms-full.txt and ask the person for their Public key (`pk_…`, Settings → Developers).

## Steps

1. `workspace_status`. Read the checklist; it says what is missing and how to fix each item. If the subscription is missing, stop and give the person the billing link: nothing works before checkout.
2. Find the framework from `package.json` and the entry files. `get_install_info` with it (`react`, `next`, `vue`, `svelte`, `angular`, `html`, `other`). It returns the Public key, API URL and snippet.
3. Install:
   - npm: `npm install @justonecx/sdk`, then call `init({ publicKey, apiUrl })` once, in the browser, after the app mounts (the `where` hint in the result says where). Next.js: a `"use client"` component inside `useEffect`, rendered from the root layout.
   - No build step: the script tag before `</body>`.
   - The Public key is public; put it in code or a public env var (`NEXT_PUBLIC_…`, `VITE_…`). Always pass `apiUrl`.
   - If the site sends a Content-Security-Policy, add the API origin to `connect-src`.
4. Signed-in users: call `identify(user.id, { email, name, plan })` on every page load after login (not only on the login event); the order relative to `init()` no longer matters. On logout `reset()`. Always pass the stable user id, and email and name whenever the app has them. An id alone is enough: with identity verification (step 5) the same id resumes the same chat history on every device and visit. Without a verified `userHash`, an id is only a label and every visit stays a new anonymous visitor in chat.
5. Identity verification (recommended; do it whenever the app has sign-in). Why: the Public key is visible to anyone, so without a server signature anyone can `identify()` as another user. Only the customer's server holds the Secret key, so this cannot be done from the browser and cannot be done for them: the person sets `JUSTONECX_SECRET_KEY` once in their own server environment. Call `get_install_info` and read `identityVerification` (order, `serverSnippets` for node/python/ruby/php/go, `commonMistakes`). Then, in this order:
   1. Find the server: where sessions or the signed-in user are built (Next route/server component, Express, Django, Rails, Laravel…). Use the matching `serverSnippets` entry in that language.
   2. Add a helper that signs `String(user.id)` and return the hash with the signed-in user (session payload or page props). For accounts also sign the account id (`accountHash`).
   3. Pass it in the browser: `identify(user.id, traits, { userHash })`, and `group(account.id, traits, { accountHash })`. Sign exactly the string you pass to `identify()`.
   4. Add `JUSTONECX_SECRET_KEY=` (empty) to `.env.example`. Tell the person to copy the Secret key from Settings → Developers (shown once, Regenerate if missed) into their server environment (hosting dashboard, server `.env`, CI secret) and redeploy. Never read `.env`, never ask for the key, never put it in browser code or a `NEXT_PUBLIC_…`/`VITE_…` variable.
   5. Only after the live site sends `userHash`, ask the person whether to turn on Require (`settings`, area `identity`, needs `confirm`; or Settings → Developers). Turning it on earlier makes every existing user unverified. Do not turn it on without a clear yes.
   6. Check: `workspace_status` shows "verified sign-ins are arriving". If not, `customers` action `verify_hash` with a `userId` and the hash tells you whether it matches. Typical causes: signed with the Public key, signed a different string than the one passed to `identify()`, key rotated but server not redeployed.
   For best results: you need the person to have the Secret key and a way to set server environment variables; if the app has no server (static site), say identity verification is not possible there and `identify()` stays unverified.
   Server-side events (webhook, payment, cron, no browser): `get_install_info` → `serverEvents` gives the ingest URLs (`<apiUrl>/ingest/events/track`, `identify`, `group`) and a curl. Call them from the customer's backend with `Authorization: Bearer $JUSTONECX_SECRET_KEY`, the same env var as above; confirm with `events` action `list`.
6. Allowed origins: the site's origin must be allowed or the SDK is blocked. Local dev: `http://localhost:<port>`. `settings` (area allowed_origins, action update) works for owners with "Make changes live"; otherwise hand over the `where_to` steps.
7. Chat widget: it comes with `init()`. Chat, business hours, response target and Help center switches are in `settings` (areas `chat`, `business_hours`, `response_target`, `help_center`); help articles are `save_content` type `help_article`.
8. Run the app, load a page, then `workspace_status` again until "SDK installed and sending events" is ok. After adding `track()` calls, `events` (action list, `eventName`) confirms each one arrived with the right properties.

{{SHARED_RULES}}
