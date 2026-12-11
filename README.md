<p align="center">
  <img src=".github/social-preview.png" alt="Briefly — an AI news aggregator that emails one ranked daily digest" width="720">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white" alt="Python 3.12+">
  <img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 17">
  <img src="https://img.shields.io/badge/OpenAI-API-412991?logo=openai&logoColor=white" alt="OpenAI API">
</p>

**Briefly** turns the day's AI updates into one short, personalized email. It collects new content from YouTube channels, the OpenAI blog, and Anthropic's news feeds, summarizes each item with an LLM, ranks the summaries against a reader profile, and emails the most relevant ones as a daily digest.

```
RSS feeds  →  transcripts & full text  →  LLM summaries  →  ranking  →  one email
```

## How it works

Briefly runs as a batch pipeline in five stages. Each stage saves its results to PostgreSQL, so a failed item can be picked up on the next run without reprocessing everything else.

| # | Stage | What happens |
| --- | --- | --- |
| 1 | **Collect** | Read the RSS feeds for the configured YouTube channels, OpenAI, and Anthropic, and store anything published within the chosen time window. |
| 2 | **Enrich articles** | Convert Anthropic articles to Markdown with Docling so the full text can be summarized. |
| 3 | **Enrich videos** | Fetch YouTube transcripts. Videos without a usable transcript are marked so they aren't retried. |
| 4 | **Summarize** | Generate a structured digest for each new item with OpenAI, validated with Pydantic. |
| 5 | **Curate and send** | Rank the recent digests against the reader profile, write a short introduction, and send the top results as an HTML and plain-text email through Gmail SMTP. |

For a walkthrough of the pipeline, data model, and AI agents, see the [architecture guide](docs/ARCHITECTURE.md).

## Tech stack

| Layer | Tools |
| --- | --- |
| Runtime | Python 3.12, managed with [uv](https://docs.astral.sh/uv/) |
| Storage | PostgreSQL 17, SQLAlchemy |
| Ingestion | feedparser, youtube-transcript-api, Docling |
| AI | OpenAI API with Pydantic models for structured output |
| Delivery | Gmail SMTP, Markdown rendered to HTML |

## Getting started

### Prerequisites

- Python 3.12+ and [uv](https://docs.astral.sh/uv/)
- PostgreSQL 17, either through Docker or installed natively
- An OpenAI API key
- A Gmail account with two-factor authentication and an [app password](https://support.google.com/accounts/answer/185833)

### Setup

```bash
uv sync
cp app/example.env .env        # then fill in your values
```

Start PostgreSQL with Docker:

```bash
docker compose -f docker/docker-compose.yml up -d
```

Or, against a native PostgreSQL install, create the database once:

```bash
createdb -h localhost -U postgres briefly
```

Either way, finish by creating the tables:

```bash
uv run python -m app.database.create_tables
```

The `.env` file needs:

| Variable | Purpose |
| --- | --- |
| `OPENAI_API_KEY` | Summaries, ranking, and the email introduction |
| `MY_EMAIL` | Sender and recipient of the digest |
| `APP_PASSWORD` | Gmail app password for SMTP |
| `POSTGRES_*` | Database connection (defaults match the Docker Compose file) |

`PROXY_USERNAME` and `PROXY_PASSWORD` are optional. If set, transcript requests go through a [Webshare](https://www.webshare.io/) proxy, which helps when YouTube rate-limits the host's IP address.

### Make My Project Yours :)

- [`app/config.py`](app/config.py) — the YouTube channel IDs to follow.
- [`app/profiles/user_profile.py`](app/profiles/user_profile.py) — the reader profile (interests, expertise, preferences) that ranking is scored against.

### Run

```bash
uv run python main.py [hours] [top_n]
```

For example, `uv run python main.py 24 10` collects the last 24 hours of content and emails the top 10 items. Both arguments default to `24` and `10`. The command exits with status `0` when the email is sent, so it can be scheduled with cron or Windows Task Scheduler.

## Project layout

```
app/
├── scrapers/    RSS collection for YouTube, OpenAI, Anthropic
├── services/    Pipeline stages, plus SMTP delivery
├── agent/       Digest, curator, and email LLM agents
├── database/    SQLAlchemy models, repository, connection
├── profiles/    Reader profile used for ranking
└── config.py    YouTube channel IDs to follow
main.py          CLI entry point
```

## Documentation

- [Architecture guide](docs/ARCHITECTURE.md) — pipeline, data model, and module ownership.
- [Testing guide](TESTING.md) — how to run and check each stage on its own.
