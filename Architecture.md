# Architecture

> **This is the single authoritative architecture document for `yt-study`.**
> The repo root `ARCHITECTURE.md` redirects here. There are no other architecture docs.

---

## Package Map

```
src/yt_study/
├── _constants.py              ← App-wide constants (defaults, limits, filenames)
├── __init__.py
│
├── cli/                       ← Typer CLI commands + helpers
│   ├── app.py                 ← Full CLI implementation (process, setup, version, config-path)
│   ├── types.py               ← Private dataclasses: ResolvedSource, _BatchVideoJob,
│   │                              _WorkerSlotManager, UserVisibleCliError, …
│   └── formatters.py          ← Rich panel / table rendering helpers
│
├── config/                    ← Application configuration
│   └── settings.py            ← AppSettings (Pydantic v2 BaseSettings), field validators,
│                                  provider → API-key mapping, get_state_dir, get_cache_db_path
│
├── domain/                    ← Pure domain objects — zero infrastructure dependencies
│   ├── events.py              ← EventType (enum), PipelineEvent (dataclass)
│   ├── results.py             ← PipelineResult, PipelineMetrics
│   └── youtube.py             ← VideoChapter, TranscriptSegment, VideoTranscript,
│                                  VideoMetadata (frozen), ParsedURL
│
├── errors/                    ← Centralised exception hierarchy
│   ├── exceptions.py          ← YtStudyError + 10 subclasses, raise_if_video_unavailable
│   └── formatting.py          ← format_user_error (domain errors → human strings)
│
├── infrastructure/            ← External adapters (YouTube, LLM)
│   ├── llm/
│   │   ├── provider.py        ← LLMProvider (LiteLLM async wrapper), UsageTotals, get_provider
│   │   └── prompts/           ← study_notes.py, chapter_notes.py, quiz.py
│   └── youtube/
│       ├── _constants.py      ← YouTube-specific constants (URLs, Innertube, user-agent, …)
│       ├── extractor/
│       │   ├── client.py      ← YouTubeExtractorClient (sync HTTP scraper)
│       │   │                      YouTubeExtractorConfig (frozen dataclass)
│       │   ├── async_client.py← AsyncYouTubeExtractorClient — async facade, all methods
│       │   │                      are coroutines that delegate to asyncio.to_thread
│       │   └── parsers.py     ← parse_transcript_payload, select_track (JSON3/XML/VTT)
│       ├── metadata.py        ← async get_video_metadata (single-page batch fetch),
│       │                          get_video_title, get_video_duration, get_video_chapters,
│       │                          get_playlist_info
│       ├── transcript.py      ← async fetch_transcript (retry + on_request hook),
│       │                          async _fetch_async
│       ├── playlist.py        ← async extract_playlist_videos, async _extract_async
│       └── parser.py          ← parse_youtube_url → ParsedURL
│
├── logging_config/            ← Centralised structlog setup
│   └── setup.py               ← configure_logging(), get_logger(), get_session_log_path()
│
├── persistence/               ← SQLite cache layer
│   ├── models.py              ← SQLAlchemy 2.0 ORM entities (VideoRecord, TranscriptRecord, …)
│   ├── schemas.py             ← Pydantic v2 read schemas (from_attributes=True)
│   ├── repository.py          ← DatabaseRepository (thread-safe singleton per DB path)
│   └── migrations.py          ← Additive column repair for older cache files
│
├── services/                  ← Business logic orchestration
│   ├── pipeline.py            ← CorePipeline: async run(), event emission, concurrency
│   ├── generation.py          ← StudyMaterialGenerator: chunking, combine, chapter/quiz gen
│   └── _limiter.py            ← get_youtube_limiter, clear_youtube_limiters (rate limiting)
│
├── ui/                        ← Terminal UI components
│   ├── dashboard.py           ← PipelineDashboard (Rich live rendering)
│   └── setup_wizard.py        ← run_setup_wizard (interactive config writer)
│
└── utils/                     ← Generic shared helpers
    ├── filenames.py           ← sanitize_filename, safe_output_path
    ├── iterables.py           ← dedupe_ordered
    └── config_helpers.py      ← parse_bool_setting, is_valid_bool_setting
```

---

## Architectural Boundaries

| Layer | May import | Must NOT import |
|-------|-----------|-----------------|
| `_constants`, `errors/`, `utils/`, `domain/` | nothing internal | — |
| `config/` | `_constants`, `errors/`, `utils/` | `services/`, `infrastructure/`, `cli/`, `ui/` |
| `logging_config/` | `config/` | `services/`, `infrastructure/`, `cli/`, `ui/` |
| `persistence/` | `domain/`, `errors/`, `config/`, `_constants` | `services/`, `cli/`, `ui/` |
| `infrastructure/` | `domain/`, `errors/`, `config/`, `utils/`, `_constants` | `services/`, `cli/`, `ui/` |
| `services/` | all of the above | `cli/`, `ui/` |
| `ui/` | `domain/`, `config/`, `services/` (events only) | `cli/` |
| `cli/` | everything | — |

**Core rule:** `services/` and `infrastructure/` never import from `cli/` or `ui/`.

---

## Exception Hierarchy

All custom exceptions live in `src/yt_study/errors/exceptions.py`.

```
YtStudyError
├── ConfigurationError          ← invalid config / missing API key
├── ValidationError             ← bad user input (URL, file path, option)
├── YouTubeError
│   ├── VideoUnavailableError   ← private / age-restricted / members-only / login-required
│   ├── TranscriptUnavailableError  ← no captions, disabled, or no usable track
│   ├── IPBlockError            ← YouTube is blocking requests from this IP/network
│   ├── PlaylistError           ← playlist fetch / access failure
│   └── ExtractionError         ← low-level HTML / Innertube parse failure
├── LLMError
│   └── LLMGenerationError      ← LLM returned error or empty result
└── PersistenceError            ← SQLite / database failure
```

`raise_if_video_unavailable(error_text, *, video_id=None)` inspects an error string
and raises `VideoUnavailableError` for any access-restriction pattern. All three access-
controlled modules (`metadata.py`, `transcript.py`, `playlist.py`) call this helper
instead of duplicating detection logic.

---

## Async Concurrency Model

All YouTube I/O is async end-to-end — there is no `asyncio.to_thread` in the pipeline
or caller code. The blocking HTTP work is encapsulated in `AsyncYouTubeExtractorClient`:

```
asyncio event loop
│
├── CorePipeline.run(video_ids)
│   └── asyncio.gather(per-video tasks, return_exceptions=True)
│       └── Each task guarded by Semaphore(max_concurrent_videos):
│           ├── await get_video_metadata(video_id)        ← 1 rate-limit slot
│           │     └── AsyncYouTubeExtractorClient.video_metadata_full()
│           │           └── asyncio.to_thread(sync_client._extract_video, url)
│           ├── await fetch_transcript(video_id)          ← 1 rate-limit slot
│           │     └── _fetch_async() → await AsyncYouTubeExtractorClient.transcript()
│           │           └── asyncio.to_thread(sync_client.transcript, ...)
│           └── [Chapter mode] asyncio.gather(chapter tasks)
│                 └── guarded by Semaphore(max_concurrent_chapters)
│
└── AsyncLimiter(youtube_requests_per_minute)  ← shared per (loop_id, rate) pair
```

`asyncio.to_thread` is an **implementation detail of `AsyncYouTubeExtractorClient`** only.
No caller ever sees it.

Key invariants:
- `return_exceptions=True` in all `asyncio.gather` calls — one failure never cancels others
- `clear_youtube_limiters()` clears shared state between tests
- `get_youtube_limiter()` keys by `(event_loop_id, rate)` so parallel pipelines share throttle

---

## YouTube Extractor Design

```
YouTubeExtractorClient (sync, blocking)
    ↑ wraps
AsyncYouTubeExtractorClient (async facade)
    .metadata(url)            → await asyncio.to_thread(sync.metadata, url)
    .chapters(url)            → await asyncio.to_thread(sync.chapters, url)
    .transcript(url, ...)     → await asyncio.to_thread(sync.transcript, ...)
    .playlist(url)            → await asyncio.to_thread(sync.playlist, url)
    .video_metadata_full(id)  → await asyncio.to_thread(sync._extract_video, url)
```

**Single-call metadata batching**: `get_video_metadata()` uses `video_metadata_full()`
to fetch title, duration, and chapters with **one HTTP scrape** (was three separate calls).

**Transcript format priority**: `TRANSCRIPT_FORMAT_PRIORITY` in `_constants.py`
controls the format-selection order: JSON3 > srv3 > srv2 > srv1 > TTML > VTT > SRT.

**Retry policy**: transcript — 3 attempts, `2^attempt`-second back-off;
playlist — 3 attempts, same back-off.

---

## Configuration

Managed by Pydantic `BaseSettings` in `src/yt_study/config/settings.py`.

**Load order (later overrides earlier):**
1. Code defaults (from `_constants.py`)
2. `~/.yt-study/config.env` (`UserConfigSource`)
3. Environment variables

**Supported keys (env / config.env):**
`DEFAULT_MODEL`, `OUTPUT_DIR`, `MAX_CONCURRENT_VIDEOS`, `YOUTUBE_REQUESTS_PER_MINUTE`,
`TEMPERATURE` (0.0–1.0), `MAX_TOKENS` (>0), `YOUTUBE_COOKIE_FILE`,
`GEMINI_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GROQ_API_KEY`,
`XAI_API_KEY`, `MISTRAL_API_KEY`, `COHERE_API_KEY`, `DEEPSEEK_API_KEY`.

**Adding a provider:**
1. Add `<NAME>_API_KEY` field to `AppSettings`
2. Add to `UserConfigSource._ALLOWED_KEYS`
3. Add to `_NATIVE_PROVIDER_API_KEYS` mapping
4. Add `model_post_init` env-sync block
5. Add detection branch in `get_api_key_name_for_model()`
6. Update `ui/setup_wizard.py` `PROVIDER_CONFIG` dict

---

## Persistence

SQLite cache at `~/.yt-study/.yt_study_cache.db` (override via `YT_STUDY_HOME` env var).

| ORM entity | Pydantic schema | Purpose |
|------------|----------------|---------|
| `VideoRecord` | `VideoSchema` | Cached video metadata |
| `TranscriptRecord` | `TranscriptSchema` | Cached transcript content |
| `RunStatsRecord` | `RunStatsSchema` | Per-run token / cost / timing |
| `ExportRecord` | `ExportRecordSchema` | Transcript export file paths |

`DatabaseRepository.get_instance(path)` returns a thread-safe singleton per path.
`upsert_video_cache()` is the single write path for successful pipeline runs.
`--force` flag bypasses the `has_video()` cache check.

**Additive migration** (`persistence/migrations.py`): adds newer columns to existing
cache DBs without data loss.

---

## Pipeline Event Model

`CorePipeline.run(video_ids, *, on_event)` communicates progress via `PipelineEvent`.

| Event | Meaning |
|-------|---------|
| `PIPELINE_START` / `PIPELINE_COMPLETE` | Run boundaries (video_id = `""`) |
| `METADATA_START` / `METADATA_FETCHED` | Single-call batch metadata fetch |
| `TRANSCRIPT_FETCHING` / `TRANSCRIPT_FETCHED` | Transcript lifecycle |
| `GENERATION_START` / `CHUNK_GENERATING` / `GENERATION_COMBINING` | Standard generation |
| `CHAPTER_GENERATING` / `CHAPTER_CHUNK_GENERATING` / `CHAPTER_COMBINING` | Chapter path |
| `QUIZ_GENERATING` / `QUIZ_CHUNK_GENERATING` / `QUIZ_COMBINING` / `QUIZ_COMPLETE` | Quiz |
| `GENERATION_COMPLETE` | Notes written to disk |
| `VIDEO_SUCCESS` / `VIDEO_SKIPPED` / `VIDEO_FAILED` | Per-video outcome |

`VIDEO_SKIPPED` — video already in SQLite cache and `--force` not set.

---

## Logging

All modules use `structlog`.

```python
import structlog
logger: structlog.stdlib.BoundLogger = structlog.get_logger(__name__)
logger.info("event.name", video_id=vid, model=model)
```

`configure_logging(state_dir)` is called once at CLI startup. Session logs written to
`~/.yt-study/logs/yt-study-{timestamp}.log`. Console output suppressed (`CRITICAL+1`).
Set `YT_STUDY_ENV=production` for JSON renderer.

---

## Generation Logic

### Standard path
`StudyMaterialGenerator.generate_study_notes()`:
1. Count tokens → if ≤ `chunk_size`: single-pass generation
2. Chunk transcript (sentence → newline → space → char priority)
3. Per-chunk generation → combine pass → final document

### Chapter path
Activated when `duration > chapter_generation_min_duration` (3600 s) AND chapters present.
Output: `{output_dir}/{safe_title}/{i:02d}_{safe_chapter}.md`

`generate_chapter_notes_concurrent()` uses `Semaphore(max_concurrent_chapters)` (default 3).

---

## CLI Commands

```bash
yt-study process <URL_OR_FILE> [--model/-m] [--output/-o] [--language/-l]
                               [--temperature/-t] [--max-tokens/-k]
                               [--force/-F] [--no-ui] [--quiz]
                               [--export-transcript txt|json]
                               [--cookie-file PATH]
yt-study setup [--force]
yt-study config-path
yt-study version
```

Input is auto-detected as: YouTube video URL / YouTube playlist URL / batch file path.

---

## Development

### Naming conventions

| Concept | Convention |
|---------|-----------|
| Public data-access object | `Repository` suffix |
| External adapter (sync) | `Client` suffix |
| External adapter (async) | `AsyncXxxClient` |
| Pydantic read schema | `Schema` suffix |
| SQLAlchemy entity | `Record` suffix |
| Domain value object | plain PascalCase |
| Private CLI dataclass | `_` prefix (`_BatchVideoJob`) |
| Private helper function | `_` prefix (`_fetch_async`) |
| Custom exception | `Error` suffix |

### Running tests

```bash
make test            # full suite
make test-cov        # with coverage report
pytest tests/test_youtube/ -q   # YouTube subsystem only
pytest tests/test_cli.py -q     # CLI tests only
```

### Makefile targets

```bash
make sync            # install / sync dependencies
make lint            # ruff + mypy
make format          # auto-format
make check           # all quality gates
```
