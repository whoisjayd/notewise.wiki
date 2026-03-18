# Architecture

> Internal guide to how `yt-study` is structured and how a processing run moves through the system.

---

## Module Map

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

| Area                    | Responsibility                                          |
| ----------------------- | ------------------------------------------------------- |
| `cli.py`                | Typer app, logging, dashboard bridge, batch dispatch    |
| `setup_wizard.py`       | Interactive config creation/update                      |
| `core/config.py`        | Runtime config loading and provider-key mapping         |
| `core/pipeline.py`      | Async orchestration, events, output writing             |
| `core/llm/generator.py` | Chunking, chapter generation, combine flow              |
| `core/llm/providers.py` | LiteLLM async wrapper                                   |
| `core/youtube/*`        | URL parsing, playlist extraction, metadata, transcripts |
| `ui/dashboard.py`       | Rich live rendering and dashboard state                 |

## Boundary Rule

`src/yt_study/core/` is business logic and should remain UI-free. Rich dashboard code belongs in the CLI or `ui/`.

---

## End-to-End Flow

### Single video

```text
CLI
  -> parse URL
  -> build CorePipeline
  -> fetch metadata
  -> fetch transcript
  -> choose strategy
  -> generate notes
  -> write Markdown
  -> emit events
```

### Playlist

```text
CLI
  -> parse playlist URL
  -> fetch playlist title
  -> extract video IDs
  -> create playlist output folder
  -> run CorePipeline over all video IDs
```

### Batch file

```text
CLI
  -> read file lines
  -> ignore blanks and comments
  -> parse each remaining entry as a video URL or playlist URL
  -> expand playlist entries into per-video jobs
  -> run all batch video jobs through one shared worker pool
  -> collect failed or private entries for the final batch summary
```

## Pipeline Events

`CorePipeline` communicates progress with `PipelineEvent`.

| Event                 | Meaning                                |
| --------------------- | -------------------------------------- |
| `PIPELINE_START`      | Whole run begins                       |
| `METADATA_START`      | Video metadata fetch begins            |
| `METADATA_FETCHED`    | Metadata fetch completed               |
| `TRANSCRIPT_FETCHING` | Transcript fetch begins                |
| `TRANSCRIPT_FETCHED`  | Transcript fetch completed             |
| `GENERATION_START`    | Standard generation path begins        |
| `CHUNK_GENERATING`    | Chunk-by-chunk generation progress     |
| `CHAPTER_GENERATING`  | Chapter-by-chapter generation progress |
| `GENERATION_COMPLETE` | File content generation completed      |
| `VIDEO_SUCCESS`       | A video completed successfully         |
| `VIDEO_FAILED`        | A video failed                         |
| `PIPELINE_COMPLETE`   | Whole run finished                     |

Pipeline-level events use an empty `video_id` sentinel.

## Concurrency Model

`CorePipeline.run()`:

- validates API keys up front
- creates one task per video ID
- uses `asyncio.gather(...)` to await them
- uses `asyncio.Semaphore(config.max_concurrent_videos)` to cap concurrency
- emits pipeline start/complete events

Concurrency differs slightly by input type:

- direct playlist runs process playlist video IDs concurrently in one pipeline run
- batch files flatten playlist entries into the same shared batch worker pool
- a failed or private batch item does not stop the remaining batch jobs

Blocking native extractor calls are pushed through `asyncio.to_thread(...)`.

---

## Metadata and Transcript Retrieval

### URL parser

Supported input forms:

- watch URLs
- `youtu.be`
- embed URLs
- shorts URLs
- playlist URLs
- watch URLs containing `list=...`

### Metadata

`core/youtube/metadata.py` uses the native extractor to fetch:

- video title
- video duration
- video chapters
- playlist title
- playlist video count

Title lookup can fail without aborting the run; the pipeline falls back to the raw video ID.

### Transcript retrieval

`core/youtube/transcript.py` uses this priority order:

1. manual transcript in preferred languages
2. generated transcript in preferred languages
3. manual transcript in any available language
4. any available transcript, translated to English when possible

Transient failures retry with exponential backoff. IP-block cases raise `YouTubeIPBlockError`.

## Generation Strategies

### Standard chunked generation

`StudyMaterialGenerator.generate_study_notes()`:

1. count tokens
2. chunk transcript when required
3. generate notes for each chunk
4. combine chunk notes into a final Markdown document

Fast path:

- if the transcript fits in one chunk, the generator uses the single-pass prompt and skips the combine phase

### Chapter-based generation

Activated when:

- duration is greater than `config.chapter_generation_min_duration`
- chapters are available

Flow:

1. split transcript by chapter boundaries
2. generate notes for each chapter
3. write one `.md` file per chapter

## Chunking Algorithm

`StudyMaterialGenerator._chunk_transcript()` uses this fallback order:

1. sentence boundaries via `. `
2. newline boundaries
3. word boundaries
4. hard character split for oversized segments

Defaults:

- `chunk_size = 4000`
- `chunk_overlap = 200`

Token counting:

- `litellm.token_counter(...)`
- fallback to `len(text) // 4`

## Output Rules

`sanitize_filename()`:

- removes `<>:"/\\|?*`
- collapses repeated whitespace
- trims names to 100 characters
- converts empty or dot-only names to `untitled`

Output patterns:

```text
Standard video: {output_dir}/{safe_title}.md
Chapter mode:   {output_dir}/{safe_title}/{i:02d}_{safe_chapter}.md
Playlist mode:  {output_dir}/{safe_playlist}/...
```

## Logging and Visibility

Logging is configured in `cli.py`.

- LiteLLM logging is suppressed early
- session log files go to `~/.yt-study/logs`
- fallback goes to `./logs` when home is not writable
- console output shows warning-level and higher messages
- successful runs print summaries and cost output in the terminal
- failed runs print a simplified user-facing failure summary plus the current log path
- detailed tracebacks stay in the session log instead of the terminal
