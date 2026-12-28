<p align="center"><img src=".github/assets/hero.png" alt="TBJ Bot Core: Shared branding, middleware, UI helpers, and status pages for all TheBooleanJulian Telegram bots" width="100%"></p>

<div align="center">

# thebooleanjulian-bot-core

**Opt-in shared building blocks for TheBooleanJulian's Telegram bots — extracted from what the bots actually do, not designed top-down.**

![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)

<!-- tbj:badges:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
[![License](https://img.shields.io/badge/license-AGPLv3%20%2F%20Commercial-00E5FF)](LICENSE)
[![thebooleanjulian.dev](https://img.shields.io/badge/by-thebooleanjulian.dev-05060D)](https://thebooleanjulian.dev)
<!-- tbj:badges:end -->

</div>

---

## What it is (and isn't)

v1 of this package was written before any bot actually used it, and it showed: it mandated a Flask-based status server, but two real bots (openclaw, clawsune) had already dropped Flask on purpose to work around a Zeabur/uvicorn port-detection bug. It shipped a `pytz` dependency that nothing imported. Nine bots declared it in `requirements.txt`; zero imported anything from it.

v2 is a rewrite based on a survey of the actual bot codebases in this fleet. It's a **toolbox, not a bootstrap sequence** — every module is independent and opt-in. Some patterns (logging setup, admin gating, a health-check contract) really are common across bots and are worth sharing. Others (which HTTP server library, whether to fail-fast on Telegram's 409 Conflict, rate limiting, timezone handling) genuinely vary bot-to-bot for real deploy/product reasons, so this package offers multiple backends or leaves them fully optional instead of picking one and forcing it everywhere.

## Modules

| Module | What it gives you | Actually common? |
|---|---|---|
| `logging_setup` | `setup_logging()` — stdout handler, silences `httpx`/`httpcore` (they log request URLs, which include the bot token), optional rotating file, optional in-memory buffer for a status page | Yes — every real bot does some form of this |
| `admin` | `admin_only()` decorator, `AdminFilter`/`AllowedChatFilter` (BaseFilter), `is_admin()` | The *need* is universal; 3 different shapes exist in the wild, so this offers all of them rather than picking one |
| `health` | `SimpleStatusServer` (stdlib `http.server`, zero deps — the Zeabur-safe default) and `FlaskStatusServer` (needs the `flask` extra) — same constructor, same rendered page | Only the *contract* (`/`, `/healthz`) is common; the transport genuinely varies by deploy target |
| `error_handling` | `error_boundary()` (per-handler try/except + friendly reply), `make_error_handler()` (Application-level; `exit_on_conflict=True` opts into the openclaw/clawsune Zeabur fail-fast pattern) | Partially — friendly-error-card is common, fail-fast-on-Conflict is deploy-topology-specific |
| `ratelimit` | `rate_limit(calls, period, key)` — per-command token bucket | No — only one bot in the fleet actually needs this; kept fully optional |
| `branding` | Palette constants, `fmt_success`/`fmt_error`/`fmt_warn`/`fmt_status_message` | Cosmetic, zero side effects, safe to adopt piecemeal |
| `utils` | SGT helpers, `mark_start()`/`fmt_uptime()`, `truncate()`, `plural()` | Only relevant if a bot schedules things or shows uptime — several bots have no timezone need at all |
| `ui` | `InlineKeyboardMarkup` builders (`confirm_keyboard`, `paginated_keyboard`, ...) | Generic PTB helpers, opt-in |

## Screenshots

_Screenshots coming soon._

## Install

```
# Base (stdlib status server only)
git+https://github.com/TheBooleanJulian/thebooleanjulian-bot-core.git@main

# With Flask status server support
git+https://github.com/TheBooleanJulian/thebooleanjulian-bot-core.git@main#egg=thebooleanjulian-bot-core[flask]
```

**Track `@main`, don't pin a tag.** The fleet's whole point is one core update reaching every bot — see "Fleet propagation" below. Pin to a tag only for a deliberate, temporary freeze (e.g. investigating a regression), and unpin once you're done.

## Fleet propagation

Bots track `@main` instead of pinning: they're not expected to manually bump a version. bot-core pushes, a canary
(**[bot-core-canary](https://github.com/TheBooleanJulian/bot-core-canary)**, no real users) catches anything broken
before it reaches a real bot, and everything else picks it up within minutes of that push.

Bots run on Cloudflare Workers and use the JS edition in [`js/`](js/). Every push to `main` that touches it triggers
`.github/workflows/propagate-workers.yml`:

1. Runs the JS tests, then deploys **bot-core-canary** built against that exact commit (`--var BOT_CORE_SHA:<sha>`).
2. Polls the canary's `/healthz` until it reports that sha with `"status": "pass"`. Anything else blocks the fan-out.
3. Deploys every bot in [`deploy/workers-fleet.json`](deploy/workers-fleet.json) the same way, each gated on its own `/healthz`.

Needs two Actions secrets: `CLOUDFLARE_API_TOKEN` ("Edit Cloudflare Workers" template) and `FLEET_GITHUB_TOKEN` (read access to private bot repos). To add a bot: depend on `thebooleanjulian-bot-core` (below), serve `healthz()` at `/healthz`, add an entry to `workers-fleet.json`.

## JS edition (Cloudflare Workers)

Dependency-free ES modules (fetch and Web APIs only), so they also run on Telegram serverless. Same opt-in idea as the Python modules:

| Module | Python counterpart | Gives you |
|---|---|---|
| `log` | `logging_setup` | JSON log lines with bot tokens redacted (including `api.telegram.org/bot<token>` URLs) |
| `telegram` | python-telegram-bot | `api(env, method, params)`, `reply()`, `verifyWebhook()` (secret_token header, constant-time) |
| `router` | handlers | `createRouter({ commands, callbacks, onMessage })`, `parseCommand()` |
| `admin` | `admin` | `isAdmin()`, `adminOnly()` from `OWNER_TELEGRAM_ID` |
| `errors` | `error_handling` | `errorBoundary()`: friendly reply, redacted error to the owner, webhook still answers 200 |
| `ratelimit` | `ratelimit` | `rateLimit()` per user/command (per-isolate, best effort) |
| `branding` | `branding` | `fmtSuccess/fmtError/fmtInfo/fmtWarn/fmtSection/fmtStatusMessage`, brand constants |
| `ui` | `ui` | `confirmKeyboard`, `backKeyboard`, `urlButtonKeyboard`, `paginatedKeyboard`, `sendLoading/editToResult` |
| `time` | `utils` | SGT formatting, `fmtSince()`, `plural`, `truncate` |
| `health` | `health` | `healthz()` (reports the bot-core sha), `statusPage()` on the Julian Unified UI tokens, `serveBrand()` for `/brand/tokens.css` |
| `db` | — | `withDb(env, ctx, sql => …)`, `dbCheck()`: Postgres on the shared Supabase project through the bot's Hyperdrive binding. Import from `thebooleanjulian-bot-core/db` only; it's the one module with a dependency (`postgres`) and needs `nodejs_compat`. Schemas and roles live in [thebooleanjulian-db](https://github.com/TheBooleanJulian/thebooleanjulian-db). |

Brand tokens come from tbj-brand: `npm run sync-brand` regenerates `js/brand-tokens.js` from tbj-brand's `dist/tokens.css`; commit and push, and the fan-out restyles every bot's status page.

```jsonc
// package.json of a bot — track main, never pin
"dependencies": { "thebooleanjulian-bot-core": "github:TheBooleanJulian/thebooleanjulian-bot-core#main" }
```

```js
import { createRouter, verifyWebhook, errorBoundary, healthz, statusPage, fmtSuccess, reply } from 'thebooleanjulian-bot-core';

const route = createRouter({ commands: { start: errorBoundary((ctx) => reply(ctx.env, ctx.message, fmtSuccess('Hi'))) } });

export default {
  async fetch(request, env, ctx) {
    const { pathname } = new URL(request.url);
    if (pathname === '/healthz') return healthz(env, { checks: { db: 'ok' } });
    if (pathname === '/') return statusPage(env, { name: 'My Bot', username: '@my_bot', commands: [['/start', 'Wake up']] });
    if (pathname === '/webhook' && verifyWebhook(request, env)) {
      ctx.waitUntil(route(await request.json(), env));
      return new Response('ok');
    }
    return new Response('not found', { status: 404 });
  }
};
```

## Quick start (Python edition)

Pick whichever pieces fit. Two full worked examples matching real bot shapes are in [`examples/`](examples/):

- [`zeabur_stdlib_bot.py`](examples/zeabur_stdlib_bot.py) — single-owner bot on Zeabur, stdlib status server, fail-fast on Conflict (openclaw/clawsune's actual shape)
- [`community_flask_bot.py`](examples/community_flask_bot.py) — owner + community command tiers, rate limiting, Flask status server (monitoring-miku's actual shape)

Minimal:

```python
from thebooleanjulian_bot_core.logging_setup import setup_logging
from thebooleanjulian_bot_core.admin import admin_only
from thebooleanjulian_bot_core.health import StatusServer  # stdlib backend
from thebooleanjulian_bot_core.utils import mark_start

setup_logging()
mark_start()

server = StatusServer(
    bot_name="My Bot",
    bot_username="@mybothandle",
    bot_description="Does one thing well.",
    commands=[("/start", "Wake up")],
    get_metrics=lambda: {"Subscribers": len(subscribers)},
)
server.start()  # binds $PORT or 8080

@admin_only(OWNER_ID)  # silent for non-owners, matching every real bot's behaviour
async def status_handler(update, context): ...
```

**Endpoints (both backends):** `GET /` status page, `GET /healthz` → `{"status": "ok"}`, `GET /logs` → last 100 buffered lines (only populated if `setup_logging(buffer=True)`).

## Bots using this library

| Service | Tracks | Notes |
|---|---|---|
| `bot-core-canary` | `@main` | Canary — gates fleet propagation, no real users. JS edition on Workers (`workers-fleet.json`) |
| `clawsune` | `@main` | First real integration: `setup_logging`, `admin_only`, `error_handling` (Python, Zeabur) |
| `miku-monday` | `@main` | JS edition on Workers: telegram, router, log, health (`workers-fleet.json`) |

v1 was declared as a dependency in 9 repos' `requirements.txt` but never actually imported by any of them — don't add a bot to this table speculatively; add it when it actually imports something and is registered in `deploy/workers-fleet.json`.

## Fleet survey (why the API looks like this)

Real Python Telegram bots found in this workspace, as of this rewrite: `openclaw`, `clawsune`, `miku-ocr`, `miku-singlish-word-of-the-day`, `mikuquest`, `monitoring-miku`, `ig-uwu-bot`, `mikew-gcal-v1`, `mikew-gcal-v3`, `accurova-loyalty/telegram_bot`. (Several other repos declare a Telegram-bot-shaped dependency but are actually Node.js, static sites, or non-bot tools — see git history / handover notes for the full exclusion list.)

`mikew-gcal-v3/health.py` had already independently built a generic Flask `StatusServer` explicitly to replace this package — its constructor shape is what `FlaskStatusServer` is modeled on.

## Versioning

Bump `version` in `setup.py` and tag a release on breaking changes:

```bash
git tag v2.0.0
git push origin v2.0.0
```

## Changelog

- **Unreleased** — Removed the Zeabur fan-out (`propagate.yml`, `deploy/propagate.py`, `deploy/fleet.json`). It was never configured (no `ZEABUR_API_TOKEN`, placeholder IDs) and failed on every merge; `propagate-workers.yml` is the only fan-out now.
- **v2.3.0** — `db` module (`thebooleanjulian-bot-core/db`): Postgres via Hyperdrive onto the shared Supabase project (one schema and role per app), replacing per-bot Redis. Adds the `postgres` driver as the package's only dependency, used only by that entry point.
- **v2.2.0** — JS edition for Cloudflare Workers (`js/`, installable from GitHub as `thebooleanjulian-bot-core`): log, telegram, router, admin, errors, ratelimit, branding, ui, time, health. Status page and `/brand/tokens.css` use the Julian Unified UI tokens from tbj-brand. New `propagate-workers.yml` + `deploy/workers-fleet.json`: canary-first fan-out to Workers, gated on each bot's `/healthz` reporting the new sha. Python edition unchanged.
- **v2.1.0** — Added fleet-wide auto-propagation: `.github/workflows/propagate.yml` redeploys `bot-core-canary` on every push to `main`, gates on its `/healthz`, and only then fans out redeploys to `deploy/fleet.json`. Reverted the "pin a tag" install guidance — bots should track `@main` now that a canary catches breakage before it reaches them.
- **v2.0.0** — Rewrite from a bottom-up survey of the actual bot fleet. Replaced the Flask-only `StatusServer` with two interchangeable backends (stdlib default + optional Flask). Split `middleware.py` into `logging_setup`, `admin`, `ratelimit`, `error_handling` — each independent and opt-in, mirroring the real shapes found (inline checks, filter classes, per-command rate limits, conflict-fail-fast vs. friendly-error-card). Dropped the unused `pytz` dependency. Removed the fabricated "Bots Using This Library" table (none of those bots existed or imported this package) and the stale Miku Monday integration example (that bot turned out to be Node.js).
- **v1.0.0** — Initial release: branding, middleware (rate_limit, admin_only, setup_logging, global error handler), UI helpers, utils, Flask-based health server. Written speculatively before any bot integrated it.

## Stack

- **Python edition** (`thebooleanjulian_bot_core/`): Python 3, standard library first; Flask only if you opt into the Flask status server.
- **JS edition** (`js/`): ES modules for Cloudflare Workers, used by the bots ported off Zeabur.
- Tests: `npm test` (`node --test`) for the JS edition; runnable Python examples in `examples/`.

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

<!-- tbj:footer:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
---

<div align="center">
<sub>Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a> · <a href="https://thebooleanjulian.dev">thebooleanjulian.dev</a></sub>
</div>
<!-- tbj:footer:end -->
