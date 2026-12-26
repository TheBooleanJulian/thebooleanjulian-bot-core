# Plan: unify Telegram bot status pages, message style, sign-off and channel CTA

Date: 2026-12-26
Owner: Julian (TheBooleanJulian)
Status: proposed, not started

## Goal

Every Telegram bot in scope shares one status page template, one client-facing message style, one "Built by TheBooleanJulian" sign-off linking to https://thebooleanjulian.dev, one "Channels subscribed" metric, and one "add @botname to your channels" call to action. Each bot adapts and styles the template to its use case.

## Scope

- In scope: active bots hosted on Cloudflare Workers and active bots that run locally.
- Out of scope: retired bots (registry status `retired`), the Zeabur-only bots until they are ported, and non-bot tools.
- Bots in scope, from `repos.toml`: miku-monday, miku-singlish-word-of-the-day, card-connect, food-analyst-bot, Supercalifragilisticex, miku-ocr, mikuquest, dontkenadoxx, ig-uwu-bot, healthy-elf-wealthy-elf, background-be-gone, tg-to-wa.

## What already exists (checked 2026-12-26)

- `thebooleanjulian-bot-core` v2.3.0 has a JS edition (Workers) with `statusPage`, `healthz`, `errorBoundary`, `admin`, `branding` (`fmtSuccess`, `fmtError`, `fmtInfo`, `fmtWarn`, `fmtSection`, `fmtStatusMessage`) and `ui` helpers. The Python edition has `StatusServer` (stdlib and Flask backends), `branding`, `ui` and `admin`.
- `statusPage` already takes `metrics`, `commands` and `sections`. miku-singlish and food-analyst-bot already pass metrics for subscribed chats and users.
- miku-singlish counts subscribed chats in its `chats` table, which is the reference for "Channels subscribed".
- miku-monday's README has an add-to-channel flow and a "Built by" footer, but no shared component.
- Other branches on bot-core, not yet reviewed: `feature/fleet-miku-ocr`, `feature/fleet-supercal`, `feature/fleet-mikew`, `feature/fleet-monitoring`.

## Subscriber count source per bot

| Bot | Source | Status |
|---|---|---|
| miku-singlish-word-of-the-day | `chats` table | Ready |
| food-analyst-bot | `users` table (people, not channels) | Ready, but a different unit; label it "Users" |
| mikuquest | `player` table, distinct chat IDs | Ready, but the code is Python/psycopg2, not Workers as the registry says |
| miku-ocr | `chat_settings` holds only chats with translate on | Needs a subscribers table |
| Supercalifragilisticex | none (single owner) | Needs a decision |
| card-connect | per-user contacts, no subscriber list | Not applicable |
| ig-uwu-bot | one `TELEGRAM_CHAT_ID` | Not applicable until ported |
| dontkenadoxx, healthy-elf-wealthy-elf, background-be-gone, tg-to-wa | not yet read | Unknown |

Decision for this plan: the shared metric is labelled "Channels subscribed" and means subscribed chats. Bots that count people use their own label. Bots with no subscriber store show "—" until they add one.

## Design

1. **Status page (JS):** keep `statusPage` as the shared template. Add a `footer` option that renders "Built by TheBooleanJulian" linking to https://thebooleanjulian.dev. Each bot passes its own name, icon, accent styling and metrics. Use the Julian Unified UI tokens only, with no new colours or fonts (AGENTS.md §14, item 9).
2. **Message style (JS):** extend `branding` with `withSignoff(text)`, which appends "Built by TheBooleanJulian · thebooleanjulian.dev". Bots opt in per message type, so status and error messages can stay plain.
3. **CTA (JS):** add `addToChannelsCta(botUsername)` to `ui`. It returns one inline URL button to a Telegram deep link that adds the bot as an admin to a channel. Check the exact deep-link parameter against Telegram's current documentation before shipping.
4. **Python edition:** mirror the footer, sign-off and CTA helpers in `branding.py` and `ui.py`, and add the footer option to `StatusServer`. Bots on Zeabur or locally get the same look.
5. **Subscriber metric:** a `metrics` entry with the label "Channels subscribed" whose value comes from a count callback the bot supplies.

## Rollout

1. `bot-core-canary` first, to check the template and footer on a no-user service.
2. Wave 0: miku-ocr.
3. Workers bots: miku-singlish-word-of-the-day, food-analyst-bot, card-connect, Supercalifragilisticex, mikuquest once ported, then the rest.
4. Local bots: background-be-gone and tg-to-wa, using the Python edition.
5. Each bot is a separate PR into its own `dev`, following `feature/*` → `dev` → `main`.

## Not in this plan (needs separate approval)

- Switching any bot from polling to webhooks (AGENTS.md §14, item 10).
- New global colours, fonts or visual identity (§14, item 9).
- New subscriber tables or other schema changes. Each one needs an additive, reversible migration (§11), reviewed separately.
- Porting Zeabur-only bots to Workers.

## Open decisions

- Exact CTA wording and button label.
- Whether the footer link should be configurable per bot.
- Whether Supercalifragilisticex should show a count at all, given it is single-owner.
- Whether the Python edition needs full parity in the first wave, or only the bots that use it.

## Verification

- JS: `npm test` (`node --test`) in bot-core, with new tests for the footer, sign-off and CTA helpers.
- Python: a smoke test that `StatusServer` renders the footer.
- Canary: check `/status` and a sample message on the canary before any real bot picks up the change.
- Not verified yet: the Telegram deep-link parameter, behaviour of the four unread bots, and the state of the `feature/fleet-*` branches.

## Repository registry

No new repository is created by this plan. Any new package or helper stays inside `thebooleanjulian-bot-core`, so `repos.toml` does not need a new entry.
