# yt-study Wiki

<<<<<<< HEAD
This wiki documents the current `yt-study` codebase, CLI behavior, configuration model, contributor workflow, and known operational issues.

## Start Here

- [Installation](Installation)
- [Usage](Usage)
- [Configuration](Configuration)
- [Architecture](Architecture)
- [Development](Development)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

## Project Summary

`yt-study` is a Python CLI that turns YouTube videos, playlists, and URL batches into Markdown study notes using:
=======
> Practical documentation for using, configuring, extending, and maintaining `yt-study`.

`yt-study` turns YouTube videos, playlists, and URL batches into Markdown study notes using transcript extraction, LLM generation, and a Rich terminal dashboard.
>>>>>>> 1fcba69 (update wiki docs)

- `Typer` for the CLI
- `Rich` for the live terminal dashboard
- `LiteLLM` for model/provider abstraction
- `youtube-transcript-api` for transcript retrieval
- `pytubefix` for metadata, playlist expansion, and chapter discovery

<<<<<<< HEAD
## Main User Flows

### First-time setup

1. Install the package.
2. Run `yt-study setup`.
3. Save `DEFAULT_MODEL`, the matching API key, `OUTPUT_DIR`, and `MAX_CONCURRENT_VIDEOS`.
4. Run `yt-study process "URL"`.

### Single video

1. Parse the URL.
2. Fetch title, duration, and chapters.
3. Fetch transcript with fallback logic.
4. Generate one Markdown file or per-chapter files.

### Playlist or batch file

1. Expand the input into multiple video IDs.
2. Process videos concurrently through the core pipeline.
3. Show progress in the dashboard.
4. Summarize successes and failures after the run completes.

## Core Behaviors Worth Knowing

- Long videos with chapters switch to per-chapter output when the duration is greater than `3600` seconds and chapters exist.
- Other videos use transcript chunking with overlap before LLM generation.
- Config is loaded from `~/.yt-study/config.env`, then overridden by environment variables.
- Logs are written to `~/.yt-study/logs/yt-study-{timestamp}.log`, with a fallback to `./logs`.
- The wiki itself is maintained as a Git submodule.

## Docs by Audience

For end users:

- [Installation](Installation)
- [Usage](Usage)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

For contributors:
=======
## Start Here

| Page | Best for | What you get |
| --- | --- | --- |
| [Installation](Installation) | New users | Install methods, first run, config path, Windows notes |
| [Usage](Usage) | Everyday use | Commands, flags, examples, output behavior |
| [Configuration](Configuration) | Power users | Real config keys, precedence, provider mapping |
| [Troubleshooting](Troubleshooting) | Failed runs | Recovery steps for API, transcript, playlist, and terminal issues |
| [FAQ](FAQ) | Quick answers | Short answers to common questions |
| [Architecture](Architecture) | Contributors | Internal flow, module boundaries, event model |
| [Development](Development) | Maintainers | Make targets, hooks, tests, docs workflow |

## Project Snapshot

| Area | Details |
| --- | --- |
| Inputs | Single video URL, playlist URL, batch file |
| Outputs | One Markdown file per video, or per-chapter Markdown for long videos |
| UI | Typer CLI + Rich live dashboard |
| LLM Layer | LiteLLM |
| YouTube Data | `youtube-transcript-api` + `pytubefix` |
| Runtime Config | `~/.yt-study/config.env` |
| Logging | `~/.yt-study/logs/yt-study-{timestamp}.log` |

## Common Paths

```text
Runtime config: ~/.yt-study/config.env
Logs:           ~/.yt-study/logs/
Wiki source:    wiki/  (Git submodule)
Main package:   src/yt_study/
Tests:          tests/
```

## Main User Flows

### First-time setup

1. Install the package.
2. Run `yt-study setup`.
3. Configure model, API key, output directory, and concurrency.
4. Run `yt-study process "URL"`.

### Single video

1. Parse the URL.
2. Fetch title, duration, chapters, and transcript.
3. Choose chapter mode or chunked mode.
4. Write Markdown output.

### Playlist or batch file

1. Expand the input into multiple video jobs.
2. Process videos concurrently through the core pipeline.
3. Show progress in the dashboard.
4. Print a success/failure summary.

## For Contributors
>>>>>>> 1fcba69 (update wiki docs)

- [Architecture](Architecture)
- [Development](Development)
- [`CONTRIBUTING.md`](../CONTRIBUTING.md)
- [`AGENTS.md`](../AGENTS.md)
<<<<<<< HEAD
=======

## Notes

- The wiki is maintained as a Git submodule.
- Root docs and wiki pages should stay aligned on commands, config keys, and output behavior.
- If a feature changes, update both the concise docs surface and the deeper reference pages.
>>>>>>> 1fcba69 (update wiki docs)
