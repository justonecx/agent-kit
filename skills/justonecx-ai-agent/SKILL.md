---
name: justonecx-ai-agent
description: Set up the JustOneCX AI agent that answers chat visitors, from start to finish - the connector in the customer's own Cloudflare account, the AI provider, what the agent knows, test questions and switching it on. Use when the user asks for an AI chatbot, AI support, automatic chat replies, or help with the Cloudflare or OpenRouter step.
---

# Set up the AI agent

The AI agent answers chat visitors from the customer's website and Help center, and hands over to a person when it is not sure. The AI runs on the customer's own account. A small program with public code, the connector, runs in their Cloudflare account and calls the AI. JustOneCX charges nothing for AI and never gets an AI key.

Needs the `justonecx` MCP server with "Make changes live" (tool `ai_agent`). With less, do steps 1 to 4, then give the person the connector address to paste under Chat → AI agent.

Do the work yourself and tell the person only what they must do: sign up, press Allow, type a key, say yes. One thing at a time, in plain words.

## Never

- Never create an account for the person, type their password, or solve a captcha or a login code. Give them the link and wait.
- Never ask for, read, print or accept an API key or token. If the person pastes one in the chat, tell them to delete that key and make a new one.
- Never connect an address that did not come from the deploy you or the person just did.
- Never change, rename or delete another Worker, and never deploy inside the person's own project.

## Steps

1. **State.** `ai_agent` action `get`. `nextStep` says what is missing. If it is connected already, go to step 6. Keep `connectionCode`.
2. **Provider.** Recommend `cloudflare`: no key, and a free amount of AI every day that is enough for several hundred short answers. Choose `openrouter` only if the person wants a certain model; they pay OpenRouter. Its free models are often full or slow, so do not suggest them for real visitors.
3. **Cloudflare account.** Ask if they have one. If not: https://dash.cloudflare.com/sign-up (free, no card). They sign up and confirm the email, then tell you.
4. **Deploy the connector.** Use A when you can run commands. It needs no GitHub account. Use B otherwise.

   **A. With commands** (Node 22 or newer). Work in a new folder outside the person's project:

   ```sh
   git clone --depth 1 https://github.com/justonecx/ai-connector ~/justonecx-ai-connector
   cd ~/justonecx-ai-connector && npm ci
   npx wrangler whoami
   ```

   - Not signed in: run `npx wrangler login`. It opens the browser. The person checks that it is Cloudflare and presses Allow.
   - More than one account: ask which one, and set `CLOUDFLARE_ACCOUNT_ID` for the next commands.
   - Check that the name is free: `npx wrangler deployments list --name justonecx-ai-connector`. An error that it does not exist is what you want. If it exists, it may serve another JustOneCX workspace: ask, and for a second workspace add `--name justonecx-ai-connector-2` to every command below.

   ```sh
   npx wrangler deploy
   printf '%s' '<connectionCode>' | npx wrangler secret put CONNECTION_CODE
   ```

   `deploy` prints the address that ends in `.workers.dev`. If it says the account has no workers.dev subdomain, the person opens Workers & Pages once in the Cloudflare dashboard, which creates it. Then deploy again.

   **B. With the button.** Needs a free GitHub or GitLab account too, because Cloudflare copies the code there. The person opens `connector.deployButtonUrl` from step 1, connects GitHub or GitLab, pastes the connection code into `CONNECTION_CODE`, leaves `OPENROUTER_API_KEY` on `none` and "Protect with Cloudflare Access" off, and presses Deploy. After about a minute they send you the address.

   **Only for OpenRouter.** The person makes a separate key with a small limit at https://openrouter.ai/settings/keys. They type it in themselves: in the Cloudflare dashboard under Workers & Pages → justonecx-ai-connector → Settings → Variables and Secrets, as a Secret named `OPENROUTER_API_KEY`, or in their own terminal with `npx wrangler secret put OPENROUTER_API_KEY`. Do not run that command for them.
5. **Check and connect.** `curl -s https://<address>/health` must show `"ready":true`, and for OpenRouter `"openrouter":{"configured":true}`. A new address can take a minute. Then show the person the address, say that visitors' messages will go there, and after a yes call `connect` with `url`, `provider` and `confirm: true`. It asks one real test question. Owners get an email.
6. **What it knows.** `add_website` with the page that has the most answers, usually the home page or the docs. The host must be in `websiteHosts`, which comes from the allowed origins. **If `websiteHosts` is empty, take care:** an empty list means JustOneCX runs on every site, and the first origin you add blocks all sites that are not listed. Ask for every address where they use JustOneCX (website, app, docs, staging, `http://localhost:<port>`), and add all of them in one go with `settings` area `allowed_origins`. Call `get` every 15 seconds until the source is `ready`, and say how many pages were read. Then ask for what a website often lacks: refunds, cancellation, support hours, what the product does not do. Save the person's answers with `add_text`, after showing the text. Do not make up rules, and do not copy internal documents.
7. **Try it.** Use `test` with at least six questions: three common ones for this product, one price, one it must hand over ("refund my last payment"), and one in another language if they have such customers. Show question, answer and source in a short table. For a wrong or missing answer, ask the person for the right one and save it with `save_answer` (`question`, `answer`, `confirm: true`): the agent trusts it over the website. Never write the facts yourself. Then `test` that question again. It allows 30 questions a minute, and each one uses the customer's AI allowance.
8. **Switch it on.** Ask: "Should the AI agent start answering visitors on your live site?" Only after a clear yes, `switch_on` with `confirm: true`. If chat is off, say so and offer to turn it on with `settings` area `chat`.
9. **Finish.** Tell them: chats it hands over are in the inbox under "Needs a person"; `switch_off` or Chat → AI agent stops it; read its replies in the first week (`replies`, or Latest replies in the tab) and correct wrong ones with `save_answer` or **Correct this answer**. With path A, the folder `~/justonecx-ai-connector` is only needed for updates.

## When something fails

- "did not accept the request" or `needs_reconnect`: `CONNECTION_CODE` is not this workspace's `connectionCode`. Put it again, then `check`.
- A login page or HTML instead of the health answer: Cloudflare Access is on for the Worker. The person turns it off in the Worker's settings.
- "refused the key": the OpenRouter key is wrong, expired or over its limit. The person makes a new one.
- "is busy" or "did not answer in time": try again once, then suggest `cloudflare` or a paid model.
- The website has 0 pages: it needs JavaScript to show text, or `robots.txt` blocks `JustOneCXBot`. Use `add_text`.
- "not one of this workspace's allowed website addresses": see the warning in step 6 before you add an origin.
- `connectorUpdateAvailable`: with path A run `git pull`, `npm ci` and `npx wrangler deploy` in the folder. Secrets stay.

{{SHARED_RULES}}
