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
| `--cookies` | Cookies.txt path for best-effort transcript auth |
| `--use-oauth` / `--no-use-oauth` | Toggle pytubefix OAuth for metadata/playlist calls |
| `--token-file` | OAuth token cache file path |
| `--save-oauth-token` / `--no-save-oauth-token` | Toggle OAuth token cache writes |
| `--auto-refresh-oauth-token` / `--no-auto-refresh-oauth-token` | Toggle stale token cache reset-and-retry |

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
yt-study process "URL" -m gemini/gemini-2.0-flash -o ./course-notes
```

Preferred transcript language order:

```bash
yt-study process "URL" -l hi -l en
```

Generation tuning:

```bash
yt-study process "URL" -t 0.4 -k 2500
```

OAuth auth for private/age-gated metadata and playlists:

```bash
yt-study process "URL" --use-oauth --save-oauth-token
```

Best-effort transcript cookies:

```bash
yt-study process "URL" --cookies ./cookies.txt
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
- each remaining line is processed independently
- batch file entries are handled sequentially, but playlist contents still use concurrent video workers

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

### Local cache behavior

- one global cache DB is stored at `~/.yt-study/.yt_study_cache.db`
- processed videos are skipped on reruns when cache records exist
- use `--force` to bypass cache and regenerate notes

### Cost summary

- each run prints a `Cost Summary` table after completion
- includes prompt tokens, completion tokens, total tokens, and estimated USD cost
- includes transcript fetch time and generation time (seconds)

## Dashboard and Summary

During processing, the CLI shows:

- total progress
- active worker statuses
- recent completions
- recent failures

After the live dashboard closes, `yt-study` prints a short summary table.

## Common Failure Modes

| Problem | Typical cause |
| --- | --- |
| Invalid URL | Unsupported or malformed input |
| Missing API key | Model/provider mismatch in config |
| Transcript failure | Captions missing, unavailable, or disabled |
| IP block | YouTube request limiting |
| Partial playlist failure | Unavailable or restricted videos |

See [Troubleshooting](Troubleshooting) for recovery steps.
