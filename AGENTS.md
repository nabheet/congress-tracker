# AGENTS.md

Daily congressional stock-trade tracker: pulls Senate electronic financial
disclosure filings and House Clerk disclosures into Postgres, one row per
filing and one row per trade. Global OpenCode rules apply in addition to this
file.

## Layout

- `pull_congress.py`: the whole pipeline (fetch, parse, upsert).
- `migrations/`: versioned SQL migrations applied in filename order.
- `queries/analysis.sql`: analysis queries.
- `tests/`: unit tests over pure parsing and database seams, no network or PDF.
- `docs/backfill.md`: re-parsing House filings with stale comment data.
- `Dockerfile`, `crontab`: container image and supercronic schedule.
- `pyproject.toml`, `uv.lock`, `pyrightconfig.json`, `.env.example`.

## Commands

Python 3.14 or newer. CI installs uv 0.13.6 and runs:

```bash
uv sync --frozen --no-dev
uv run python -m py_compile pull_congress.py
uv run pyright pull_congress.py
uv run ruff check .
uv run ruff format --check .
uv run pytest tests/ --cov=pull_congress --cov-fail-under=90
npx -y markdownlint-cli2
```

Run locally with `uv sync` then `uv run python pull_congress.py`. Copy
`.env.example` to `.env` (gitignored) for local config.

## Traps

- A new migration takes the next three-digit prefix in `migrations/`; the
  runner applies it once and records it in `schema_version`. Never edit an
  applied migration.
- Pulls are idempotent and skip filings that already have parsed trades;
  `REFRESH_HOUSE=1` forces a House re-parse.
- `STALE_DAYS` exits nonzero when a source's newest parsed filing is old.
- House PDFs fall back to tesseract optical character recognition (OCR); tests
  must not call the network or read real PDFs.
- CI builds the Docker image and publishes it to GitHub Container Registry on
  pushes to `main` and version tags; do not publish from a checkout.
