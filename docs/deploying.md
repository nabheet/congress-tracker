# Deploying

This repository ships the pull script and a container image. It does not assume
a particular orchestrator. The script needs three things:

- a Postgres database reachable via the `PG_*` variables (see `.env.example`),
- the database password in a file named by `POSTGRES_PASSWORD_FILE`,
- a way to run `pull_congress.py` on the schedule in `crontab`.

## Container image

`docker build -t congress-pull:latest .` builds an image based on
`python:3.15-slim` that:

- installs `tesseract-ocr` and `tesseract-ocr-eng` for scanned House periodic
  transaction reports (PTRs) in Portable Document Format (PDF);
- installs `uv` 0.13.6 and runs `uv sync --frozen --no-dev`;
- copies `pull_congress.py`, `crontab`, and `migrations/`;
- runs `supercronic /app/crontab` as the command.

`crontab` schedules the pull daily at 08:00 UTC, before Senate electronic
Financial Disclosure (eFD) business-hours load. Logs go to stdout.

Deploy the image with plain `docker run`, Compose, Docker Swarm, Kubernetes, or
a host cron running `uv run python pull_congress.py`. The script applies any new
`migrations/*.sql` automatically on the next run and records them in
`schema_version`.

## Local run outside the image

Copy `.env.example` to `.env` and fill in the values; `.env` is gitignored. The
script loads `.env` if present and real environment variables win. Running
`uv run python pull_congress.py` performs one pull.

## Image publishing

Continuous integration (CI) builds the Docker image on every push and pull
request. Pushes to `main` and version tags publish the image to the GitHub
Container Registry (`ghcr.io/<owner>/<repo>`); do not publish from a checkout.
