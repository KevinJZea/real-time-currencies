# AGENTS.md — real-time-currencies

Single source of truth for any LLM or engineer working in this repository. Read this
file fully before making changes. Greenfield project; the decisions below are
authoritative, not suggestions.

## 1. Project Overview & Mission

Production-grade, real-time dashboard of simulated currency prices, built as a
senior-level portfolio piece. No authentication, free public access. The value of this
project is in the engineering: real-time delivery over WebSockets, adaptive system
behavior, time-series storage with retention/downsampling, observability, and
documented trade-offs — not in feature count.

Core behavior:

- A backend price engine generates a new price ("tick") per currency on a schedule.
  Each tick moves the price by a uniformly random **absolute** amount in
  `[-0.00005, +0.00005]` (half a pip). Prices are floor-clamped at `0.00001` and can
  never reach zero or below.
- **Adaptive tick frequency**: the engine ticks every **30 seconds** by default. While
  at least one client is subscribed (WebSocket), it ticks every **5 seconds**. When the
  last subscriber disconnects, it returns to 30 seconds.
- Dashboard: table of all currencies (name, previous price, current price, lowest ever,
  highest ever, sparkline), a normalized performance chart (all currencies rebased to
  100%), and a correlation heatmap.
- Currency detail page: additional data plus a price evolution chart with
  1H / 1D / 1W / 1M / All ranges.
- All ticks are stored in **UTC**; the UI displays UTC with explicit labels.

Currency seeds (authoritative starting prices, USD per 1 unit):

| Currency | Starting price |
|----------|---------------|
| EUR | 1.08500 |
| GBP | 1.27200 |
| CHF | 1.13500 |
| CAD | 0.73200 |
| AUD | 0.66400 |
| NZD | 0.59800 |
| SGD | 0.74400 |

Honesty requirement: each currency is an independent random walk, so true correlations
are zero. The correlation heatmap displays sampling noise — label it as such in the UI
and explain it in the README. Never present it as market insight.

## 2. Tech Stack & Architecture (authoritative)

Monorepo: one GitHub repository with two independent apps, `apps/web` and `apps/api`.
No cross-language workspace tooling; each app owns its own dependencies.

### Frontend — `apps/web` (pnpm, Node 24 LTS)

- Astro (static output) with React islands hydrated via `@astrojs/react`. Keep the
  hydrated surface minimal: the dashboard and detail page are React islands; static
  chrome is Astro components.
- TypeScript strict mode. No `any`.
- Tailwind CSS v4 (CSS-first config) + shadcn/ui.
- TanStack Query: create one `QueryClient` **per island**, never at module scope;
  `staleTime > 0` to avoid refetch storms.
- Data layer: Axios `POST` to `/graphql` for queries/mutations; `graphql-ws` for
  subscriptions. A subscription is just another writer into the TanStack Query cache
  (`queryClient.setQueryData` on each tick); all components read one cache.
- Types: `graphql-codegen` generates typed documents from the backend's schema SDL.
- Charts: `lightweight-charts` (detail-page price evolution), ECharts (dashboard
  normalized chart, correlation heatmap, sparklines). Two libraries is a deliberate
  trade-off — document it in the README.
- Visual design: dark trading-terminal aesthetic (dark theme, monospace numerals,
  green/red deltas).
- Hosted on Vercel (Hobby plan — non-commercial personal project, compliant with
  Vercel's terms).

### Backend — `apps/api` (uv, Python 3.12)

- FastAPI + Strawberry GraphQL. Single `/graphql` endpoint: HTTP for
  queries/mutations, WebSocket for subscriptions (`graphql-transport-ws`; Strawberry
  supports both WS protocols by default). No authentication.
- Price engine: asyncio background task. Authoritative state lives in memory; every
  tick publishes to subscribers first, then persists to Postgres.
- Fan-out: in-process asyncio pub/sub. All subscriber connections live in one FastAPI
  instance.
- Data access: SQLAlchemy 2 (async) + asyncpg + Alembic migrations.
- Config: `pydantic-settings`; Pydantic is used **only** for settings — Strawberry
  owns the API types. No duplicate Pydantic schema layer.
- Logging: `structlog`, JSON output in production, pretty console in development.
- Hosted on Render (Free tier), kept warm by a cron-job.org pinger hitting `/health`
  every minute (beats Render's 15-minute spin-down).

### Database — Supabase (Free tier), plain Postgres

No TimescaleDB, no extensions. Plain Postgres with composite primary keys.

Schema:

- `currencies` — one hot row per currency: `code`, `name`, `last_price`,
  `prev_price`, `min_ever`, `max_ever`, `updated_at`. Updated on every tick; the
  engine resumes from this table on restart.
- `ticks` — raw ticks: `currency_id`, `ts` (UTC), `price`. PK `(currency_id, ts)`.
  Retain 3 days.
- `ohlc_1m`, `ohlc_5m`, `ohlc_1d` — downsampled buckets:
  `currency_id`, `bucket_start`, `open`, `high`, `low`, `close`.
  PK `(currency_id, bucket_start)`. Retention: 1m → 30 days, 5m → 180 days,
  1d → forever. OHLC buckets preserve true high/low, so "lowest/highest ever" survives
  raw-tick deletion (also tracked live in `currencies`).

Downsampling and retention run in an **in-app idempotent asyncio job** (no pg_cron):
periodically aggregate raw ticks into buckets with `ON CONFLICT` upserts, then delete
rows past each tier's retention window. Idempotent so restarts are safe.

Steady-state size ≈ 150–200 MB worst case — comfortable under Supabase Free's 500 MB.

Chart range → data source mapping: 1H → `ticks` (or 1m), 1D → `ohlc_1m`,
1W / 1M → `ohlc_5m`, All → `ohlc_1d`.

### No Redis — deliberate

Single FastAPI instance → in-process pub/sub suffices; engine state is in memory;
there is nothing for Redis to do. The README documents this decision and the scale-out
path (Redis pub/sub for fan-out) if the API ever runs multiple instances. Do not
introduce Redis.

## 3. Repository Structure

```
real-time-currencies/
├── apps/
│   ├── web/                     # Astro frontend (pnpm)
│   │   ├── src/
│   │   │   ├── components/      # Astro + React components, feature-based
│   │   │   ├── islands/         # hydrated React islands (dashboard, detail)
│   │   │   ├── lib/             # GraphQL client, codegen output, utils
│   │   │   └── styles/          # Tailwind v4 CSS-first config
│   │   ├── e2e/                 # Playwright tests
│   │   └── package.json
│   └── api/                     # FastAPI backend (uv)
│       ├── app/
│       │   ├── main.py          # FastAPI app, engine startup, /health
│       │   ├── engine/          # price engine: random walk, adaptive interval
│       │   ├── graphql/         # Strawberry schema: queries, subscriptions
│       │   ├── db/              # SQLAlchemy models, session, downsampler
│       │   ├── settings.py      # pydantic-settings
│       │   └── observability/   # structlog, Sentry, /metrics
│       ├── migrations/          # Alembic
│       └── pyproject.toml
├── .github/workflows/           # CI: lint, typecheck, unit, E2E
├── docker-compose.yml           # Postgres only (postgres:17)
├── Makefile                     # canonical task runner
├── package.json                 # minimal: hosts husky + lint-staged only
└── README.md
```

The root `package.json` exists solely to host git hooks (husky + lint-staged). No
runtime dependencies at the root.

## 4. Commands

`make` targets are the canonical entry points:

| Command | What it does |
|---|---|
| `make dev` | compose up Postgres + run API (`uvicorn --reload`) + run web (`astro dev`) |
| `make db-up` / `make db-down` | start / stop the local Postgres container |
| `make migrate` | `alembic upgrade head` |
| `make codegen` | export Strawberry schema SDL, then run graphql-codegen in `apps/web` |
| `make lint` | ESLint (web) + `ruff check` (api) |
| `make format` | Prettier (web) + `ruff format` (api) |
| `make typecheck` | `tsc` (web) + mypy (api) |
| `make test` | Vitest (web) + pytest (api) |
| `make e2e` | Playwright against the local stack |

Raw per-app equivalents:

- `apps/api`: `uv run uvicorn app.main:app --reload --port 8000` · `uv run pytest` ·
  `uv run ruff check .` · `uv run mypy .` · `uv run alembic upgrade head`
- `apps/web`: `pnpm dev` · `pnpm build` · `pnpm preview` · `pnpm test` ·
  `pnpm lint` · `pnpm codegen`
- Infra: `docker compose up -d` / `docker compose down`

Environment variables (never committed; `.env` files are gitignored):

- `apps/api`: `DATABASE_URL`, `SENTRY_DSN`, `ENVIRONMENT` (via pydantic-settings)
- `apps/web`: `PUBLIC_API_URL` — `http://localhost:8000/graphql` in dev, the Render
  URL in production

Ports: API `8000`, Astro dev server `4321`.

## 5. Code Conventions & Style

- TypeScript strict; no `any`. Python fully typed; mypy must pass.
- Feature-based folder structure on both sides.
- Conventional Commits (`feat:`, `fix:`, `chore:`, …).
- Lint/format: ESLint + Prettier (web); ruff (api).
- Pre-commit (husky + lint-staged): ESLint/Prettier on staged JS/TS files, ruff on
  staged Python files. mypy runs in CI only — too slow for hooks.
- UTC everywhere for storage and timestamps; the UI renders UTC with explicit labels.
- Comments convention: concise comments **only** on non-obvious code — brief
  "why it exists + what it does" notes on difficult or unintuitive functions and
  files. Never long comments. Intuitive code gets none. Comments must be readable by
  both AI agents and humans.
- Dependencies are added with the app's own manager (`pnpm add` in `apps/web`,
  `uv add` in `apps/api`) — never manually edited lockfiles.

## 6. Project-Specific Best Practices

- Engine ordering: publish to subscribers **first**, persist after — a slow DB write
  must never delay a tick reaching clients.
- Floor clamp at `0.00001`: `next_price = max(price + step, 0.00001)`.
- Adaptive interval: one single source of truth for the current tick interval, driven
  by the live subscriber count (0 subscribers → 30s; ≥1 → 5s). The interval change
  must not create or leak asyncio tasks on every transition.
- On startup the engine: seeds missing currencies from the seed table above
  (idempotent), resumes `last_price`/`min_ever`/`max_ever` from `currencies`, and
  starts the downsampler.
- The GraphQL subscription payload for each tick includes: currency, previous price,
  current price, lowest ever, highest ever — the dashboard table consumes exactly
  this, with no extra queries.
- Islands: hydrate as little as possible. Charts live inside their islands; anything
  static stays an Astro component.
- Do not refetch via HTTP what subscriptions already deliver into the cache; use
  `staleTime > 0` and let the subscription be the cache writer while the page is open.
- Never generate fake precision: prices are 5-decimal values; format consistently
  (monospace numerals, green/red deltas).

## 7. Testing Guidelines

- Web unit/component: Vitest + Testing Library, colocated with components.
- API: pytest + pytest-asyncio, HTTP over the ASGI transport via `httpx.AsyncClient`.
  Required test coverage:
  - Engine invariants: a price is **always > 0** after any number of ticks, and every
    per-tick delta lies within `[-0.00005, +0.00005]` of the previous price.
  - Adaptive interval: 30s default, 5s with ≥1 subscriber, back to 30s after the last
    disconnect.
  - Downsampler: correct OHLC bucket values, upsert idempotency, retention deletions.
- Browser E2E: Playwright against the real local stack (compose Postgres + uvicorn +
  Astro preview). Must include the two-context live-sync test: two browser contexts
  open the dashboard; a new tick becomes visible in both within a bounded time.

## 8. CI & Deployment

- GitHub Actions on every PR and push: lint + typecheck + unit + E2E, with a Postgres
  service container for API and E2E jobs. All gates are merge-blocking.
- Deployment (all free tiers):
  - Vercel: `apps/web` static build.
  - Render: `apps/api` — uvicorn without `--reload`; WebSockets supported.
  - Supabase: Postgres. Align the local `postgres:17` compose image major version
    with the Supabase project's Postgres version.
  - cron-job.org: GET `/health` every minute (keep-warm for Render).
- FastAPI CORS is configured for the Vercel origin.

## 9. Observability

- `/health` endpoint: liveness plus a DB connectivity check.
- Sentry (free tier): errors + performance tracing, both the FastAPI SDK and the
  browser SDK.
- UptimeRobot (free): HTTPS monitor on `/health`, email alerts.
- Grafana Cloud (free): scrapes the public `/metrics` endpoint (prometheus-client).
  Export at minimum: tick count/rate, active subscribers, open WebSocket connections,
  HTTP and WS latency.
- Logging: structlog JSON to stdout (Render captures it); pretty console in dev.

## 10. Verification & Delivery Rules

Before declaring any task done:

1. `make lint` and `make typecheck` pass.
2. `make test` passes; new behavior is covered by tests (engine changes must touch the
   invariant tests in §7).
3. Anything touching the engine, subscriptions, or dashboard flows: `make e2e` passes.
4. Commit message follows Conventional Commits.

README.md is a first-class deliverable: it must describe what the project is, why this
architecture, and the trade-offs made — including: two chart libraries, no Redis and
the scale-out path, adaptive tick frequency (why 30s default / 5s subscribed), the
honest framing of correlation on synthetic data, plain Postgres + downsampling instead
of TimescaleDB, and the 500 MB retention strategy on Supabase Free. Keep it current.
