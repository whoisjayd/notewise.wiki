# Usage

> Command guide for processing videos, playlists, and batch files with `yt-study`.

---

## Command Overview

| Command | Purpose |
| --- | --- |
| `yt-study setup` | Run the interactive setup wizard |
| `yt-study setup --force` | Reconfigure even if config already exists |
| `yt-study process [OPTIONS] URL_OR_FILE` | Generate notes from a video, playlist, or batch file |
| `yt-study config-path` | Show the runtime config file path |
| `yt-study version` | Show installed package version |

## Main Command

```bash
yt-study process [OPTIONS] URL_OR_FILE
```

`URL_OR_FILE` can be:

- a single YouTube video URL
- a playlist URL
- a text file containing one URL per line

## `process` Options

| Option | Meaning |
| --- | --- |
| `--model`, `-m` | Override the configured model |
| `--output`, `-o` | Override the output directory |
| `--language`, `-l` | Preferred transcript languages, repeatable |
| `--temperature`, `-t` | Override generation temperature |
| `--max-tokens`, `-k` | Override maximum response tokens |
| `--force`, `-F` | Bypass cache skips and reprocess videos |
| `--no-ui` | Disable the Rich dashboard and print plain progress lines |
| `--quiz` | Generate a multiple-choice quiz beside the study notes |

## Quick Examples

Single video:

```bash
yt-study process "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

Playlist:

```bash
yt-study process "https://www.youtube.com/playlist?list=PLAYLIST_ID"
```

Batch file:

```bash
yt-study process urls.txt
```

Custom model and output:

```bash
yt-study process "URL" -m gemini/gemini-2.5-flash -o ./course-notes
```

Preferred transcript language order:

```bash
yt-study process "URL" -l hi -l en
```

Generation tuning:

```bash
yt-study process "URL" -t 0.4 -k 2500
```

Force a re-run and write a quiz:

```bash
yt-study process "URL" --force --quiz
```

Headless mode for CI, cron, or log piping:

```bash
yt-study process "URL" --no-ui
```

---

## Processing Modes

### Single video flow

1. Parse the video URL.
2. Fetch metadata and transcript.
3. Choose chapter mode or chunked generation.
4. Write Markdown output.

### Playlist flow

1. Fetch playlist title.
2. Extract playlist video IDs.
3. Create a sanitized playlist folder under the output directory.
4. Process videos concurrently up to `MAX_CONCURRENT_VIDEOS`.

### Batch file flow

Example `urls.txt`:

```text
# comments are allowed
https://www.youtube.com/watch?v=VIDEO_1

https://www.youtube.com/playlist?list=PLAYLIST_ID
https://youtu.be/VIDEO_2
```

Rules:

- empty lines are ignored
- lines starting with `#` are ignored
- each remaining line is parsed as a video URL or playlist URL
- playlist URLs are expanded into per-video jobs inside the batch run
- all batch video jobs share one worker pool capped by `MAX_CONCURRENT_VIDEOS`
- one failed or private batch entry does not stop the remaining entries
- batch failures are collected and shown together after the batch finishes

---

## Output Behavior

### Standard output

```text
output/
  Video Title.md
```

### Chapter mode output

```text
output/
  Video Title/
    01_Intro.md
    02_Setup.md
    03_Implementation.md
```

### Playlist output

```text
output/
  Playlist Name/
    Video One.md
    Long Video/
      01_Intro.md
```

### Filename rules

- filesystem-unsafe characters are removed
- repeated whitespace is collapsed
- names are limited to 100 characters
- same-title video collisions are kept by appending ` (VIDEO_ID)` to the later note
  filename or chapter folder name

### Local cache behavior

- one global cache DB is stored at `~/.yt-study/.yt_study_cache.db`
- processed videos are skipped on reruns when cache records exist
- use `--force` to bypass cache and regenerate notes
- sign-in-only videos and playlists are not supported; use public or unlisted URLs

### Setup model selection

- `yt-study setup` shows only native provider models
- deprecated and non-text models are hidden
- when LiteLLM discovery is unavailable or incomplete, the wizard falls back to curated stable model lists

### Cost summary

- successful runs print a `Cost Summary` table after completion
- includes prompt tokens, completion tokens, total tokens, and estimated USD cost
- includes transcript fetch time and generation time (seconds)

### Quiz output

- standard runs write `Video Title_quiz.md` beside the main notes file
- chapter-mode runs write `Video Title/Video Title_quiz.md` inside the chapter folder

## Dashboard and Summary

During processing, the CLI shows:

- total progress
- active worker statuses
- recent completions
- recent failures

After the live dashboard closes:

- successful runs print a short summary plus the cost table
- failed runs print a simplified failure panel with the current log file path
- raw tracebacks stay in the session log instead of the terminal

## Common Failure Modes

| Problem | Typical cause |
| --- | --- |
| Invalid URL | Unsupported or malformed input |
| Missing API key | Model/provider mismatch in config |
| Transcript failure | Captions missing, unavailable, or disabled |
| IP block | YouTube request limiting |
| Partial playlist failure | Unavailable or restricted videos |

See [Troubleshooting](Troubleshooting) for recovery steps.
