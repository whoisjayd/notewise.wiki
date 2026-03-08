# Architecture

This page describes the current implementation in `src/yt_study/`.

## Top-Level Structure

```text
src/yt_study/
  cli.py
  setup_wizard.py
  core/
    config.py
    pipeline.py
    llm/
      generator.py
      providers.py
    prompts/
      study_notes.py
      chapter_notes.py
    youtube/
      parser.py
      metadata.py
      transcript.py
      playlist.py
  ui/
    dashboard.py
```

## Separation of Concerns

### `cli.py`

- defines the Typer application
- configures logging
- checks config presence
- runs the setup wizard when needed
- parses input as video, playlist, or batch file
- owns the Rich dashboard and summary rendering

### `core/`

Pure business logic. This area should not import Rich UI components.

- `config.py`: config loading, provider key mapping, env synchronization
- `pipeline.py`: orchestration, event emission, output writing, concurrency
- `llm/generator.py`: token counting, transcript chunking, generation flow
- `llm/providers.py`: LiteLLM wrapper
- `youtube/`: URL parsing, playlist extraction, transcript retrieval, metadata

### `ui/dashboard.py`

Owns the Rich live dashboard state and rendering.

## End-to-End Flow

Single video:

```text
CLI
  -> parse URL
  -> build CorePipeline
  -> fetch metadata
  -> fetch transcript
  -> choose generation strategy
  -> write Markdown
  -> emit success/failure events
  -> render dashboard + summary
```

Playlist:

```text
CLI
  -> parse playlist URL
  -> fetch playlist title
  -> extract video IDs
  -> create playlist output directory
  -> run CorePipeline on all video IDs
  -> render dashboard + summary
```

Batch file:

```text
CLI
  -> read URLs from file
  -> process each entry sequentially
  -> each entry may still process playlist items concurrently
```

## Pipeline Events

`CorePipeline` communicates progress with `PipelineEvent`.

Event types in `EventType`:

- `METADATA_START`
- `METADATA_FETCHED`
- `TRANSCRIPT_FETCHING`
- `TRANSCRIPT_FETCHED`
- `GENERATION_START`
- `CHUNK_GENERATING`
- `CHAPTER_GENERATING`
- `GENERATION_COMPLETE`
- `VIDEO_SUCCESS`
- `VIDEO_FAILED`
- `PIPELINE_START`
- `PIPELINE_COMPLETE`

The CLI bridges those events into dashboard worker states and the final summary table.

## Concurrency Model

`CorePipeline.run()`:

- validates API keys
- emits `PIPELINE_START`
- creates one task per video ID
- uses `asyncio.gather(...)` to await all tasks
- uses `asyncio.Semaphore(config.max_concurrent_videos)` to limit concurrent video processing
- emits `PIPELINE_COMPLETE` at the end

Blocking YouTube library calls are wrapped with `asyncio.to_thread(...)`.

## Metadata and Transcript Retrieval

### URL parsing

`core/youtube/parser.py` supports:

- standard watch URLs
- `youtu.be` short links
- embed URLs
- shorts URLs
- playlist URLs
- watch URLs with `list=...`

### Metadata

`core/youtube/metadata.py` uses `pytubefix` to fetch:

- title
- duration
- chapters
- playlist title and count

Failures in title retrieval fall back to the raw video ID.

### Transcript retrieval

`core/youtube/transcript.py` uses `youtube-transcript-api` with this priority order:

1. manual transcript in preferred languages
2. generated transcript in preferred languages
3. manual transcript in any available language
4. any available transcript, translated to English when possible

It retries transient failures with exponential backoff and raises `YouTubeIPBlockError` for rate-limit/IP block cases.

## Generation Strategies

### Standard chunked generation

Implemented in `StudyMaterialGenerator.generate_study_notes()`.

Flow:

1. count tokens
2. split transcript into chunks if needed
3. generate notes for each chunk
4. combine chunk notes into one final Markdown document

Fast path:

- if the transcript fits within `config.chunk_size`, the generator uses a single-pass prompt and skips the combine step

### Chapter-based generation

Implemented by `CorePipeline`, not by the combined chapter helper for persisted files.

Activation rule:

- duration must be greater than `config.chapter_generation_min_duration`
- chapters must be present

Flow:

1. split the transcript by chapter boundaries
2. generate notes for each chapter
3. write one `.md` file per chapter into a video-specific folder

## Chunking Algorithm

`StudyMaterialGenerator._chunk_transcript()` uses this fallback order:

1. sentence boundaries via `. `
2. newline boundaries
3. word boundaries
4. hard split by character count when a segment is still too large

Additional details:

- target size defaults to `4000` tokens
- overlap defaults to `200` tokens
- overlap is built from the tail of the previous chunk
- token counting uses `litellm.token_counter()` and falls back to `len(text) // 4`

## File Naming and Output

`sanitize_filename()`:

- removes `<>:"/\\|?*`
- collapses repeated whitespace
- trims length to 100 characters
- converts empty or dot-only names to `untitled`

Output rules:

- normal videos write `output_dir / "{sanitized_title}.md"`
- long chapter-based videos write `output_dir / sanitized_title / "{i:02d}_{sanitized_chapter}.md"`
- playlists create a sanitized playlist folder before per-video output

## Logging

Logging is configured in `cli.py`.

- LiteLLM logging is suppressed early
- session log files go to `~/.yt-study/logs`
- if that path cannot be created, logging falls back to `./logs`
- console logging uses Rich and only shows warning-level or higher events

## Testing Map

- `tests/test_cli.py`
- `tests/test_config.py`
- `tests/test_setup_wizard.py`
- `tests/test_ui.py`
- `tests/test_llm/`
- `tests/test_pipeline/`
- `tests/test_youtube/`

The tests emphasize mocked external services, deterministic pipeline behavior, and event/output correctness.
