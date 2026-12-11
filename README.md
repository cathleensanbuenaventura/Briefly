# Briefly

Briefly is an AI news aggregator that turns the day's AI updates into one short, personalized email.

It collects new content from YouTube channels, the OpenAI blog, and Anthropic's news feeds, summarizes each item with an LLM, ranks the summaries against a reader profile, and emails the most relevant ones as a daily digest.

## How it works

Briefly runs as a batch pipeline in five stages. Each stage saves its results to PostgreSQL, so a failed item can be picked up again on the next run without reprocessing everything else.

1. **Collect:** read the RSS feeds for the configured YouTube channels, OpenAI, and Anthropic, and store anything published within the chosen time window.
2. **Enrich articles:** convert Anthropic articles to Markdown with Docling so the full text can be summarized.
3. **Enrich videos:** fetch YouTube transcripts. Videos without a usable transcript are marked so they aren't retried.
4. **Summarize:** generate a structured digest for each new item with OpenAI, validated with Pydantic.
5. **Curate and send:** rank the recent digests against the reader profile, write a short introduction, and send the top results as an HTML and plain-text email through Gmail SMTP.

For a detailed walkthrough of the pipeline, data model, and AI agents, see the [architecture guide](docs/ARCHITECTURE.md).

## Tech stack

- **Language:** Python 3.12, managed with uv
- **AI:** OpenAI API, with Pydantic models for structured output
- **Data:** PostgreSQL 17 (Docker Compose), SQLAlchemy
- **Content sources:** feedparser, youtube-transcript-api, Docling, BeautifulSoup
- **Delivery:** Gmail SMTP, with Markdown rendered to HTML

## Getting started

### Prerequisites

- Python 3.12+ and [uv](https://docs.astral.sh/uv/)
- Docker
- An OpenAI API key
- A Gmail account with two-factor authentication and an [app password](https://support.google.com/accounts/answer/185833)

### Setup

```bash
uv sync
docker compose -f docker/docker-compose.yml up -d
cp app/example.env .env        # then fill in your values
uv run python -m app.database.create_tables
```

The `.env` file needs:

| Variable | Purpose |
| --- | --- |
| `OPENAI_API_KEY` | Summaries, ranking, and the email introduction |
| `MY_EMAIL` | Sender and recipient of the digest |
| `APP_PASSWORD` | Gmail app password for SMTP |
| `POSTGRES_*` | Database connection (defaults match the Docker Compose file) |

### Run

```bash
uv run python main.py [hours] [top_n]
```

For example, `uv run python main.py 24 10` collects the last 24 hours of content and emails the top 10 items. The command exits with status `0` when the email is sent, so it can be scheduled with cron or Windows Task Scheduler.

See [TESTING.md](TESTING.md) for how to run and check each stage on its own.

## Customizing

- **Sources:** add or remove YouTube channels in [`app/config.py`](app/config.py).
- **Interests:** edit the reader profile in [`app/profiles/user_profile.py`](app/profiles/user_profile.py) to change how items are ranked.
- **Prompts:** the summarizer, curator, and email agents are in [`app/agent`](app/agent).

## Roadmap

- Automated tests and database migrations
- Retries and timeouts for feed requests and AI calls
- A built-in scheduler and support for multiple recipients

## License

[MIT](LICENSE)
