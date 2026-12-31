# congress-tracker

Daily congressional stock-trade tracker: pulls Senate electronic Financial
Disclosure (eFD) and Clerk of the House filings into Postgres, with one row per
filing and one row per disclosed trade.

For journalists, researchers, and traders watching congressional stock trades.

## Quick start

Prerequisites:

- Python 3.14 or newer and [uv](https://docs.astral.sh/uv/).
- A reachable Postgres database (default name `congress`, user `postgres`).
  Create the database before the first run; the script creates and migrates the
  tables itself.
- A file containing the database password, with its path in
  `POSTGRES_PASSWORD_FILE`.
- Optional: `tesseract` for optical character recognition (OCR) of scanned
  House periodic transaction reports (PTRs). The Docker image installs it.

```sh
cp .env.example .env
printf '%s' 'your-db-password' > /path/to/password-file
# Edit .env: set PG_HOST, PG_PORT, PG_DB, PG_USER, and POSTGRES_PASSWORD_FILE
# to the absolute path of that password file.
uv sync
uv run python pull_congress.py
```

On success the first run logs the applied migrations, then `senate done: ...`,
`house done: ...`, and `done`. The script exits nonzero if a source fails or its
newest parsed filing is older than `STALE_DAYS` (default `10`).

## What it does

- **Senate eFD**: periodic transaction reports with ticker-level trade data from
  the `efdsearch.senate.gov` JSON API. The API ignores filer and report-type
  filters, so the pull captures every PTR in the date window; paper filings are
  logged and skipped.
- **House Clerk**: the bulk financial disclosure index (ZIP/XML) provides one
  row per filing, and trade-level data is parsed from each PTR PDF's text layer.
  Scanned image-only PDFs fall back to OCR with confidence tiers; low-confidence
  OCR rows are logged and skipped. Two text layouts are handled: the common
  amount-on-anchor-line form and a columnar variant.
- **Idempotent pulls**: filings upsert by natural key, and re-runs skip filings
  that already have parsed trades. The container schedule runs one pull daily.

The container runs the script daily under `supercronic`; a local run performs
one pull. Side effects: network requests to the Senate and House sites, and
inserts/updates in the `filings` and `trades` tables.

## Configuration

Copy `.env.example` to `.env` and edit it. The script loads `.env` if present;
real environment variables win. `.env.example` documents every variable.

| Variable | Default | Purpose |
| --- | --- | --- |
| `PG_HOST` / `PG_PORT` | `db` / `5432` | Postgres host and port |
| `PG_DB` / `PG_USER` | `congress` / `postgres` | Database and user |
| `POSTGRES_PASSWORD_FILE` | `/run/secrets/postgres_password` | File holding the database password |
| `DAYS_BACK` | `30` | Senate days to pull when no range is set |
| `START_DATE` / `END_DATE` | none | Explicit ISO date range (Senate only) |
| `REFRESH_HOUSE` | `0` | Re-parse existing House PTR filings and replace their trades |
| `STALE_DAYS` | `10` | Exit nonzero when a source's newest parsed filing is older |
| `MIGRATIONS_DIR` | `migrations` | Directory of `.sql` migrations |
| `PTR_MAX_ATTEMPTS` | `3` | House PTR download/parse attempts before skipping |

## Data coverage and backfills

`DAYS_BACK` is a rolling window of Senate submission dates. Paper filings and
late-published electronic filings can fall outside a short window, so run a
wider idempotent pass periodically:

```sh
DAYS_BACK=365 uv run python pull_congress.py
START_DATE=2025-01-01 END_DATE=2026-12-31 uv run python pull_congress.py
```

Force a full House re-parse with `REFRESH_HOUSE=1 uv run python pull_congress.py`.
See [docs/backfill.md](docs/backfill.md) for wide-pull cadence, when a
re-parse is needed, and the targeted single-filing alternative.

## Schema and layout

SQL migrations in `migrations/` apply in filename order and are tracked in the
`schema_version` table. `migrations/001_init.sql` defines `filings` (natural
key, one per disclosure) and `trades` (ticker, owner, transaction type, amount
range, dates, raw JSONB payload).

```text
pull_congress.py   main script (fetch, parse, upsert)
migrations/        versioned SQL migrations
queries/           analysis SQL (see "Analyzing the data")
tests/             unit tests (parsing and database seams; no network or PDF)
Dockerfile         container image
crontab            schedule (supercronic format)
docs/backfill.md   wide Senate pulls and House PTR re-parsing
docs/deploying.md  container build, runtime requirements, and deployment
```

## Adding a migration

1. Create the next numbered file in `migrations/`, such as `003_<name>.sql`.
2. Rebuild and redeploy the service (restarting the container is enough).
3. The runner applies it once and records it in `schema_version`. Never edit an
   applied migration.

## Deploying

Build the image with:

```sh
docker build -t congress-pull:latest .
```

See [docs/deploying.md](docs/deploying.md) for the runtime requirements,
container schedule, migrations, and image publishing.

## Analyzing the data

Ready-to-run SQL queries live in `queries/analysis.sql`: overview, filers,
tickers, amounts, timing, owners, asset classes, and buy/sell skew. Run them
against the database, with `DATABASE_URL` set to a psql connection string:

```sh
psql "$DATABASE_URL" -f queries/analysis.sql
# parameterized example: all trades for one ticker
psql "$DATABASE_URL" -v ticker=NVDA -f queries/analysis.sql
```

Every section of the file documents its output columns in a comment.

## Development

```sh
uv sync
uv run pyright pull_congress.py
uv run ruff check .
uv run ruff format --check .
uv run pytest tests/ --cov=pull_congress --cov-fail-under=90
npx -y markdownlint-cli2
```

The tests cover pure parsing and database seams and never call the network or
read real PDFs. Continuous integration (CI) runs these checks, builds the
Docker image, and publishes the image to the GitHub Container Registry on pushes
to `main` and version tags.

## License

Released under the MIT license; see [LICENSE](LICENSE).
