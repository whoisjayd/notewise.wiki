# yt-study Wiki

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

- `Typer` for the CLI
- `Rich` for the live terminal dashboard
- `LiteLLM` for model/provider abstraction
- `youtube-transcript-api` for transcript retrieval
- `pytubefix` for metadata, playlist expansion, and chapter discovery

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

- [Architecture](Architecture)
- [Development](Development)
- [`CONTRIBUTING.md`](../CONTRIBUTING.md)
- [`AGENTS.md`](../AGENTS.md)
