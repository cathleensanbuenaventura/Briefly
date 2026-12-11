# Testing & Environment Guide

This project has **no automated test suite**. "Is it working?" is answered by running
the pipeline in layers and checking what lands in the database and your inbox.

---

## 1. One-time setup

```powershell
uv sync                                                # create .venv from uv.lock
docker compose -f docker/docker-compose.yml up -d      # Postgres 17 on localhost:5432
Copy-Item app/example.env .env                         # then edit .env (see below)
uv run python -m app.database.create_tables            # create the 4 tables
```

### `.env` (repo root)

Copied from [`app/example.env`](app/example.env). Required values:

| Variable | Purpose | Notes |
|---|---|---|
| `OPENAI_API_KEY` | Digest + ranking + email-intro LLM calls | Needed for stages 3–5. |
| `MY_EMAIL` | Recipient (and sender) of the digest | |
| `APP_PASSWORD` | Gmail auth for SMTP | Must be a Gmail **App Password**; the account needs 2FA enabled. |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` / `POSTGRES_HOST` / `POSTGRES_PORT` | DB connection | Defaults already match `docker/docker-compose.yml`. |
| `PROXY_USERNAME` / `PROXY_PASSWORD` | *Optional* Webshare residential proxy | Only needed if YouTube blocks transcript requests from your IP. |

---

## 2. Run it in layers — smallest first

Each layer verifies the one below it. Run everything with `uv run` from the repo root.

| Command | Proves | Success looks like |
|---|---|---|
| `uv run python -m app.scrapers.youtube` | YouTube RSS + transcript fetch | Prints a transcript string, then a list of videos. Empty list / `None` transcript = feed or IP problem. |
| `uv run python -m app.scrapers.openai` | OpenAI RSS | Runs with no exception (it doesn't print — inspect in a REPL or add a `print`). |
| `uv run python -m app.scrapers.anthropic` | Anthropic RSS + docling markdown | Prints markdown of an article. |
| `uv run python -m app.runner` | **Stage 1** — scrape → DB | Prints `YouTube videos: N / OpenAI articles: N / Anthropic articles: N`, then check the DB. |
| `uv run python -m app.services.process_anthropic` | **Stage 2a** — fill Anthropic markdown | Prints `Total / Processed / Failed`. |
| `uv run python -m app.services.process_youtube` | **Stage 2b** — fill YouTube transcripts | Prints `Processed / Unavailable / Failed`. |
| `uv run python -m app.services.process_digest` | **Stage 3** — summarize (needs `OPENAI_API_KEY`) | Per-item `✓ Successfully created digest` log lines. |
| `uv run python -m app.services.process_curator` | Diagnostic ranking (not in the pipeline) | Prints a top-10 ranked list. |
| `uv run python -m app.services.process_email` | **Stages 4–5** — rank, compose, send | Logs the email intro, then `Email sent successfully!`. Check your inbox. |
| `uv run python -m app.services.email` | Gmail SMTP only | Sends "Test from Python" to yourself — isolates email-credential problems. |
| `uv run python main.py` | The whole pipeline | See section 4. |

---

## 3. Checking the database directly

```powershell
docker exec -it briefly-db psql -U postgres -d briefly -c "select count(*) from youtube_videos; select count(*) from openai_articles; select count(*) from anthropic_articles; select count(*) from digests;"
```

Useful follow-ups:

```sql
select video_id, transcript is null as no_transcript from youtube_videos;
select id, article_type, title from digests order by created_at desc limit 10;
```

A `transcript` value of `__UNAVAILABLE__` means "tried, no captions available" — not a bug.

---

## 4. Full pipeline

```powershell
uv run python main.py                 # default: 24h window, top 10
uv run python main.py 48 15           # 48h window, top 15
```

[`app/daily_runner.py`](app/daily_runner.py) logs a numbered banner per stage with `✓` counts:

```
[1/5] Scraping articles from sources...
✓ Scraped 3 YouTube videos, 1 OpenAI articles, 2 Anthropic articles
...
[5/5] Generating and sending email digest...
✓ Email sent successfully with 6 articles
```

Two hard success signals:

- **Exit code is `0` only if the email actually sent.** Check with `echo $LASTEXITCODE`.
- **An email arrives** at `MY_EMAIL` with a greeting, a preview paragraph, and ~10 linked summaries.

---

## 5. Things that look broken but aren't

- A stage can print `Processed: 0` and still exit fine — nothing new was in the time
  window. Widen it: `uv run python main.py 168 10`.
- Scrapers **swallow all exceptions** (e.g. [`youtube.py`](app/scrapers/youtube.py) `get_transcript`).
  A YouTube IP block, a rate limit, and a caption-less video all look identical
  (transcript comes back `None`). If transcripts are *always* empty, set the proxy vars.
- `process_email` **re-sends on every run** as long as any digest sits in the window —
  a duplicate email is expected, not a fault.
- Stages 3 and 5 cost OpenAI credits and need a valid key. A bad key surfaces as
  `Error generating digest:` / `Error ranking digests:` lines followed by empty results.

---

## 6. General process for verifying a piece of functionality

1. **Find the smallest callable** (`_extract_video_id`, `get_latest_videos`, …).
2. **Call it in isolation:**
   ```powershell
   uv run python -c "from app.scrapers.youtube import YouTubeScraper; print(YouTubeScraper().get_latest_videos('UCawZsQWqfGSbCI5yjkdVkTA', hours=720))"
   ```
3. **Assert an invariant, not an exact value:** right type, non-empty, ID format,
   `published_at` in the past.
4. **Check the side effect** where it lands (DB row, file, inbox) — not just the return value.
5. **Force the error path:** feed a bad ID, confirm it degrades the way you expect.
6. Once proven manually, **freeze it as a `pytest` test** so you never re-check by hand.

---

## 7. Entry points reference

| Command | Does |
|---|---|
| `python main.py [hours] [top_n]` | Full daily pipeline; exit 0 only if email sent. |
| `python -m app.daily_runner` | Same, with default args. |
| `python -m app.runner` | Stage 1 only — scrape and store, no enrichment. |
| `python -m app.services.process_anthropic` | Stage 2a — fill Anthropic markdown. |
| `python -m app.services.process_youtube` | Stage 2b — fill YouTube transcripts. |
| `python -m app.services.process_digest` | Stage 3 — summarize ready items. |
| `python -m app.services.process_curator` | Diagnostic — rank recent digests and print (not in pipeline). |
| `python -m app.services.process_email` | Stages 4–5 — rank, compose, send. |
| `python -m app.scrapers.{youtube,openai,anthropic}` | Ad-hoc scraper smoke tests. |
| `python -m app.database.create_tables` | Create the schema. |
| `python -m app.services.email` | Send a hardcoded test email to yourself. |

Always run module entry points with `python -m` from the repo root.
