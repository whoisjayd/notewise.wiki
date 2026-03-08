# Usage

<<<<<<< HEAD
The main command is:
=======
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
>>>>>>> 1fcba69 (update wiki docs)

```bash
yt-study process [OPTIONS] URL_OR_FILE
```

`URL_OR_FILE` can be:

- a single YouTube video URL
- a playlist URL
- a text file containing one URL per line

<<<<<<< HEAD
## Command Reference

### `yt-study setup`

Runs the interactive setup wizard.

```bash
yt-study setup
yt-study setup --force
```

### `yt-study process`

Generate notes from a video, playlist, or batch file.
=======
## `process` Options

| Option | Meaning |
| --- | --- |
| `--model`, `-m` | Override the configured model |
| `--output`, `-o` | Override the output directory |
| `--language`, `-l` | Preferred transcript languages, repeatable |
| `--temperature`, `-t` | Override generation temperature |
| `--max-tokens`, `-k` | Override maximum response tokens |

## Quick Examples

Single video:
>>>>>>> 1fcba69 (update wiki docs)

```bash
yt-study process "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

<<<<<<< HEAD
### `yt-study config-path`

Show the runtime config file location.

```bash
yt-study config-path
```

### `yt-study version`

Show the installed CLI version.

```bash
yt-study version
```

## `process` Options

### `--model`, `-m`

Override the configured model for one run.

```bash
yt-study process "URL" -m gemini/gemini-2.0-flash
yt-study process "URL" -m gpt-4o
```

### `--output`, `-o`

Override the output directory.

```bash
yt-study process "URL" -o ./course-notes
```

### `--language`, `-l`

Declare preferred transcript languages. This option can be repeated.

```bash
yt-study process "URL" -l hi -l en
```

### `--temperature`, `-t`

Override the generation temperature for one run.

```bash
yt-study process "URL" -t 0.4
```

Valid range: `0.0` to `1.0`.

### `--max-tokens`, `-k`

Override the maximum response tokens for one run.

```bash
yt-study process "URL" -k 2500
```

## Single Video Flow

Example:

```bash
yt-study process "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

What happens:

1. The URL parser extracts the video ID.
2. The pipeline fetches title, duration, and chapters.
3. The transcript fetcher tries manual captions, generated captions, other languages, and translation when appropriate.
4. The generator decides between:
   - chapter mode for long videos with chapters
   - chunked single-file mode for everything else
5. Markdown is written to the output directory.

## Playlist Flow

Example:

```bash
yt-study process "https://www.youtube.com/playlist?list=PLAYLIST_ID"
```

What happens:

1. The playlist name is fetched.
2. Video IDs are extracted from the playlist.
3. A sanitized playlist folder is created under the selected output directory.
4. Videos are processed concurrently up to `MAX_CONCURRENT_VIDEOS`.
5. The dashboard shows active worker slots and recent completions/failures.

## Batch File Flow

Example `urls.txt`:

```text
# comments are allowed
https://www.youtube.com/watch?v=VIDEO_1

https://www.youtube.com/playlist?list=PLAYLIST_ID
https://youtu.be/VIDEO_2
```

Run:
=======
Playlist:

```bash
yt-study process "https://www.youtube.com/playlist?list=PLAYLIST_ID"
```

Batch file:
>>>>>>> 1fcba69 (update wiki docs)

```bash
yt-study process urls.txt
```

<<<<<<< HEAD
Rules:

- empty lines are ignored
- lines starting with `#` are ignored
- each remaining line is processed as an independent input
- batch mode processes entries sequentially at the file level, while playlists still process contained videos concurrently

## Output Behavior

### Standard output

Shorter videos or videos without chapter mode produce:

```text
output/
  Video Title.md
```

### Chapter mode

Videos longer than one hour with detected chapters produce:

```text
output/
  Video Title/
    01_Intro.md
    02_Setup.md
    03_Implementation.md
```

### Filename sanitization

Unsafe characters such as `< > : " / \\ | ? *` are removed. Titles are trimmed and limited to 100 characters.

## Dashboard and Summary

During processing, the CLI renders a Rich live dashboard that includes:

- total progress
- active worker statuses
- recent completions
- recent failures

After the live dashboard closes, the CLI prints a summary table for recent successes and failures.

## Practical Examples

Single video with custom model:

```bash
yt-study process "https://youtu.be/dQw4w9WgXcQ" -m openai/gpt-4o-mini
```

Single video with explicit output directory:

```bash
yt-study process "https://youtu.be/dQw4w9WgXcQ" -o ./notes
```

Playlist with lower temperature:

```bash
yt-study process "https://youtube.com/playlist?list=PLAYLIST_ID" -t 0.3
```

Video with explicit transcript language order:

```bash
yt-study process "https://youtu.be/dQw4w9WgXcQ" -l en -l es
```

## Common Failure Modes

- invalid input URL
- missing API key for the selected model
- transcript unavailable or disabled
- YouTube IP block or rate limiting
- partial playlist failure due to unavailable items

See [Troubleshooting](Troubleshooting) for recovery paths.
=======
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
>>>>>>> 1fcba69 (update wiki docs)
