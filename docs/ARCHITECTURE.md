# Briefly Architecture

Briefly is a batch-oriented AI news aggregator. It collects recent items from YouTube, OpenAI, and Anthropic feeds; enriches items with transcripts or full markdown; creates one AI-generated digest per item; ranks the available digests against a user profile; and sends a personalized HTML and Markdown email.

This document describes the architecture that exists in the repository today. The application is currently a Python command-line pipeline backed by PostgreSQL. There is no web API or user-facing web application in this branch.

## System At A Glance

```mermaid
flowchart LR
    CLI[main.py] --> PIPE[Daily pipeline]
    PIPE --> SOURCES[Source scrapers]
    SOURCES --> RAW[(PostgreSQL source tables)]
    RAW --> ENRICH[Enrichment services]
    ENRICH --> RAW
    RAW --> DIGEST[Digest service]
    DIGEST --> LLM1[OpenAI: digest generation]
    DIGEST --> DIGESTS[(digests table)]
    DIGESTS --> CURATE[Curator service]
    PROFILE[User profile] --> CURATE
    CURATE --> LLM2[OpenAI: relevance ranking]
    CURATE --> EMAIL[Email service]
    EMAIL --> LLM3[OpenAI: email introduction]
    EMAIL --> SMTP[Gmail SMTP]
    SMTP --> INBOX[User inbox]

    DB[PostgreSQL container] -. hosts .-> RAW
```

## Runtime Entry Points

| Entry point | Responsibility | Typical invocation |
| --- | --- | --- |
| [`main.py`](../main.py) | CLI entry point; parses `hours` and `top_n` | `python main.py 24 10` |
| [`app/daily_runner.py`](../app/daily_runner.py) | Orchestrates the complete five-stage pipeline and returns a result summary | `run_daily_pipeline(hours, top_n)` |
| [`app/runner.py`](../app/runner.py) | Runs source scrapers and persists newly discovered source items | `run_scrapers(hours)` |
| [`app/database/create_tables.py`](../app/database/create_tables.py) | Creates SQLAlchemy tables | `python app/database/create_tables.py` |
| `docker/docker-compose.yml` | Runs the PostgreSQL dependency | `docker compose -f docker/docker-compose.yml up -d` |

The process exits with status `0` only when the email stage succeeds. Earlier stages may report per-item failures while allowing the batch to continue.

## End-To-End Pipeline

```mermaid
sequenceDiagram
    participant C as CLI
    participant P as daily_runner
    participant R as runner
    participant S as RSS/YouTube
    participant DB as Repository/PostgreSQL
    participant E as Enrichment services
    participant D as DigestAgent
    participant Q as CuratorAgent
    participant M as EmailAgent
    participant SMTP as Gmail SMTP

    C->>P: run_daily_pipeline(hours, top_n)
    P->>R: run_scrapers(hours)
    R->>S: fetch recent feed entries
    S-->>R: typed source models
    R->>DB: bulk insert new source records
    P->>E: process Anthropic markdown
    E->>DB: read missing markdown
    E->>S: convert article URL to markdown
    E->>DB: update markdown
    P->>E: process YouTube transcripts
    E->>DB: read missing transcripts
    E->>S: fetch transcript
    E->>DB: update transcript or unavailable marker
    P->>D: process digests
    D->>DB: read eligible undigested content
    D->>D: generate structured summary with OpenAI
    D->>DB: insert digest if absent
    P->>Q: generate email digest
    Q->>DB: read recent digests
    Q->>Q: rank against USER_PROFILE
    Q->>M: provide ranked article details
    M->>M: generate structured introduction
    M->>SMTP: send text and HTML alternatives
    SMTP-->>C: delivery result
```

### Stage 1: Source collection

[`app/runner.py`](../app/runner.py) creates one scraper for each source and applies the configured time window. It converts scraper models into dictionaries and uses bulk repository methods for persistence.

- [`app/scrapers/youtube.py`](../app/scrapers/youtube.py) reads a YouTube channel RSS feed, skips Shorts, and returns videos newer than the cutoff. Transcript lookup is deferred to stage 3.
- [`app/scrapers/openai.py`](../app/scrapers/openai.py) reads the OpenAI RSS feed and maps entries to `OpenAIArticle`.
- [`app/scrapers/anthropic.py`](../app/scrapers/anthropic.py) reads three Anthropic RSS feeds, removes duplicate GUIDs, and maps entries to `AnthropicArticle`.
- [`app/config.py`](../app/config.py) currently contains the configured YouTube channel IDs.

The source window is a discovery filter, not a database cleanup policy. Existing records remain available for later enrichment and digest creation.

### Stage 2: Anthropic content enrichment

[`app/services/process_anthropic.py`](../app/services/process_anthropic.py) selects Anthropic rows whose `markdown` is null, converts each URL using `Docling` through `AnthropicScraper.url_to_markdown`, and stores the result. A failed conversion leaves the row eligible for a future run.

### Stage 3: YouTube transcript enrichment

[`app/services/process_youtube.py`](../app/services/process_youtube.py) selects videos with no transcript, calls `YouTubeScraper.get_transcript`, and stores either the transcript text or the `__UNAVAILABLE__` marker. The marker prevents repeated attempts for videos known to have no usable transcript.

### Stage 4: Digest generation

[`app/services/process_digest.py`](../app/services/process_digest.py) asks the repository for content that has not yet received a digest. It includes:

- YouTube videos with a usable transcript
- All persisted OpenAI articles
- Anthropic articles with markdown populated

[`app/agent/digest_agent.py`](../app/agent/digest_agent.py) sends up to the first 8,000 characters of content to OpenAI model `gpt-4o-mini` and parses the response into the Pydantic `DigestOutput` contract. [`app/database/repository.py`](../app/database/repository.py) stores the result using the deterministic digest ID `{article_type}:{article_id}`.

### Stage 5: Personalization and delivery

[`app/services/process_email.py`](../app/services/process_email.py) reads recent digests, ranks them using [`app/agent/curator_agent.py`](../app/agent/curator_agent.py), and generates the email introduction using [`app/agent/email_agent.py`](../app/agent/email_agent.py).

- The curator uses `gpt-4.1`, a low temperature, and the profile in [`app/profiles/user_profile.py`](../app/profiles/user_profile.py).
- The email agent uses `gpt-4o-mini` to produce a greeting and short introduction.
- `top_n` limits the articles included in the final email.
- [`app/services/email.py`](../app/services/email.py) renders both Markdown/plain text and HTML alternatives, then sends through Gmail SMTP over SSL.

## Module Ownership

```mermaid
flowchart TB
    subgraph Entry[Entry and orchestration]
        main[main.py]
        daily[app/daily_runner.py]
        runner[app/runner.py]
    end
    subgraph Inputs[External inputs]
        yt[YouTube RSS and transcripts]
        oa[OpenAI RSS]
        an[Anthropic RSS and pages]
    end
    subgraph Domain[Application domain]
        scrapers[app/scrapers]
        services[app/services]
        agents[app/agent]
        profile[app/profiles]
    end
    subgraph Storage[Persistence]
        repo[Repository]
        models[SQLAlchemy models]
        conn[Connection and engine]
        postgres[(PostgreSQL)]
    end
    subgraph Delivery[Output]
        email[SMTP and renderers]
    end

    main --> daily --> runner
    runner --> scrapers
    scrapers --> Inputs
    daily --> services
    services --> agents
    services --> repo
    agents --> profile
    repo --> models --> conn --> postgres
    services --> email
```

| Area | Files | Architectural role |
| --- | --- | --- |
| Orchestration | `main.py`, [`app/daily_runner.py`](../app/daily_runner.py), [`app/runner.py`](../app/runner.py) | Coordinates stages and converts exceptions into pipeline results/logs |
| Source adapters | [`app/scrapers`](../app/scrapers) | Integrates with RSS, YouTube transcript API, and Docling |
| Application services | [`app/services`](../app/services) | Coordinates enrichment, digest production, ranking, and email delivery |
| AI agents | [`app/agent`](../app/agent) | Encapsulates OpenAI prompts and typed response parsing |
| User personalization | [`app/profiles/user_profile.py`](../app/profiles/user_profile.py) | Supplies the single in-code profile used for ranking and email tone |
| Persistence | [`app/database`](../app/database) | Defines tables, creates sessions, and exposes repository operations |
| Operations | [`docker/docker-compose.yml`](../docker/docker-compose.yml), [`app/example.env`](../app/example.env) | Provides local PostgreSQL and configuration template |

## Persistence Model

```mermaid
erDiagram
    YOUTUBE_VIDEOS {
        string video_id PK
        string title
        string url
        string channel_id
        datetime published_at
        text description
        text transcript
        datetime created_at
    }
    OPENAI_ARTICLES {
        string guid PK
        string title
        string url
        datetime published_at
        text description
        string category
        datetime created_at
    }
    ANTHROPIC_ARTICLES {
        string guid PK
        string title
        string url
        datetime published_at
        text description
        string category
        text markdown
        datetime created_at
    }
    DIGESTS {
        string id PK
        string article_type
        string article_id
        string url
        string title
        text summary
        datetime created_at
    }
    YOUTUBE_VIDEOS ||--o| DIGESTS : "youtube:video_id"
    OPENAI_ARTICLES ||--o| DIGESTS : "openai:guid"
    ANTHROPIC_ARTICLES ||--o| DIGESTS : "anthropic:guid"
```

The relationship from a source table to `digests` is logical rather than a database foreign key. `Digest.id` is the application-level uniqueness boundary. Repository reads also use the presence of `transcript` and `markdown` to model enrichment state.

## Configuration And External Dependencies

Configuration is loaded from environment variables with `python-dotenv`. The template is [`app/example.env`](../app/example.env).

| Variable | Used by | Purpose |
| --- | --- | --- |
| `OPENAI_API_KEY` | AI agents | OpenAI Responses API authentication |
| `MY_EMAIL` | Email service | Sender and default recipient |
| `APP_PASSWORD` | Email service | Gmail SMTP app password |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_HOST`, `POSTGRES_PORT` | Database connection and Compose | PostgreSQL connection settings |
| `PROXY_USERNAME`, `PROXY_PASSWORD` | YouTube scraper | Optional Webshare proxy for transcript requests |

The runtime dependencies and Python version are defined in [`pyproject.toml`](../pyproject.toml). PostgreSQL 17 is supplied by Compose; the application itself runs as a local Python process in the current repository.

## Local Startup Path

1. Copy [`app/example.env`](../app/example.env) to `.env` and provide the OpenAI and Gmail values.
2. Start PostgreSQL: `docker compose -f docker/docker-compose.yml up -d`.
3. Create tables: `python app/database/create_tables.py`.
4. Run the batch: `python main.py [hours] [top_n]`.

For example, `python main.py 24 10` collects the last 24 hours and emails the top 10 ranked digests. A database connection is created when database modules are imported, so PostgreSQL and its environment configuration need to be available before running application commands.

## Operational Characteristics

- **Batch and sequential:** source calls and item processing occur sequentially inside one process.
- **Idempotent inserts:** source IDs and digest IDs are checked before inserts.
- **Partial progress:** each enrichment and digest item is processed independently; failures are counted and logged.
- **Retry behavior:** failed Anthropic conversion remains pending; YouTube failures are marked unavailable and are not retried by the normal selector.
- **Stateful stages:** each stage communicates through PostgreSQL rather than in-memory objects from the previous stage.
- **Single destination:** the current email service sends to `MY_EMAIL` unless an explicit recipient list is passed.
- **No scheduler in code:** `daily_runner.py` is callable as a daily job, but scheduling must be provided externally.

## Current Boundaries And Risks

These are important navigation landmarks for future work:

- The repository has no tests and no migration framework; table evolution currently depends on `Base.metadata.create_all`.
- The repository creates sessions but does not expose an explicit close or context-manager boundary.
- The RSS scrapers depend on live network responses and do not add request timeouts or retry policies.
- AI calls have no explicit retry or rate-limit handling. Individual failures become `None` or an empty ranking.
- Digest ranking and email generation trust model output after Pydantic parsing; there is no validation that every ranked ID belongs to the fetched digest set or that ranks are unique.
- The three source tables are separate and the logical digest relation is polymorphic, which keeps the current implementation simple but makes cross-source querying and referential integrity application-owned.
- `OpenAIScraper` and `AnthropicScraper` instantiate `DocumentConverter`, but only the Anthropic enrichment path currently uses document conversion.
- HTML rendering escapes article titles and URLs, but generated summary and introduction Markdown is rendered as HTML without a separate sanitization policy.

## Extension Guide

| Desired change | Start here | Preserve |
| --- | --- | --- |
| Add an RSS source | Add a typed scraper under [`app/scrapers`](../app/scrapers), a model/table or normalized storage strategy, repository methods, and a runner branch | Stable source ID and UTC `published_at` values |
| Add a YouTube channel | [`app/config.py`](../app/config.py) | Channel IDs are the source configuration boundary |
| Change digest behavior | [`app/agent/digest_agent.py`](../app/agent/digest_agent.py) | Keep `DigestOutput` compatible with persistence |
| Change personalization | [`app/profiles/user_profile.py`](../app/profiles/user_profile.py) and [`app/agent/curator_agent.py`](../app/agent/curator_agent.py) | Ranking IDs must match repository digest IDs |
| Change email format or provider | [`app/services/email.py`](../app/services/email.py) and [`app/services/process_email.py`](../app/services/process_email.py) | Keep plain-text fallback and delivery result reporting |
| Add scheduling | External scheduler or deployment configuration around `main.py` | Pass an explicit window and preserve process exit status |
| Evolve schema | [`app/database/models.py`](../app/database/models.py) and a new migration approach | Do not rely on `create_all` for destructive production changes |

## Navigation Shortcuts

- Start at [`main.py`](../main.py) for the user-visible execution path.
- Follow the five stages in [`app/daily_runner.py`](../app/daily_runner.py).
- Inspect source acquisition in [`app/runner.py`](../app/runner.py) and [`app/scrapers`](../app/scrapers).
- Inspect state transitions in [`app/database/repository.py`](../app/database/repository.py).
- Inspect AI prompts and response contracts in [`app/agent`](../app/agent).
- Inspect delivery and HTML rendering in [`app/services/process_email.py`](../app/services/process_email.py) and [`app/services/email.py`](../app/services/email.py).