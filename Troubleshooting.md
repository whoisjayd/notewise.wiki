# Troubleshooting

<<<<<<< HEAD
This page focuses on operational failures you are likely to hit while using `yt-study`.
=======
> Recovery guide for the most common `yt-study` failures.

---

## Quick Triage

| Symptom | Likely cause | First thing to try |
| --- | --- | --- |
| Missing API key error | model/provider mismatch | rerun `yt-study setup --force` |
| Transcript fetch failure | captions unavailable or disabled | retry with `-l en` |
| Playlist extraction failure | inaccessible playlist or unstable YouTube response | retry later |
| IP block/request block | YouTube throttling | reduce concurrency |
| Unicode terminal crash | legacy Windows console encoding | use `chcp 65001` or Windows Terminal |
>>>>>>> 1fcba69 (update wiki docs)

## Missing API Key

Symptoms:

- CLI exits before processing starts
<<<<<<< HEAD
- message mentions `Missing API Key`
- output names the expected environment variable
=======
- output mentions `Missing API Key`
- message names the expected environment variable
>>>>>>> 1fcba69 (update wiki docs)

Fix:

1. run `yt-study setup --force`
2. confirm the correct key exists in `~/.yt-study/config.env`
3. verify the selected model matches that key family

Examples:

- `gemini/...` -> `GEMINI_API_KEY`
- `gpt...` or `openai/...` -> `OPENAI_API_KEY`
- `anthropic/...` or `claude...` -> `ANTHROPIC_API_KEY`

## Transcript Not Available

Symptoms:

- transcript fetch fails immediately
- errors mention transcripts disabled or unavailable

What to check:

1. captions may be disabled by the creator
2. the video may be private, removed, or region-restricted
3. your requested languages may not exist

What to try:

```bash
yt-study process "URL" -l en
yt-study process "URL" -l hi -l en
```

The transcript fetcher already tries manual captions, generated captions, other languages, and translation to English when possible.

## YouTube IP Block or Request Block

Symptoms:

- errors mention blocked requests or IP block
- playlist or transcript fetching starts failing repeatedly

What to try:

1. wait and retry later
2. lower `MAX_CONCURRENT_VIDEOS`
3. retry from another network or IP

Suggested config adjustment:

```dotenv
MAX_CONCURRENT_VIDEOS=1
```

## Playlist Extraction Failures

Symptoms:

- playlist processing retries and then fails
- some playlist items succeed while others fail

Possible causes:

- private or deleted videos
- temporary YouTube failures
- malformed or inaccessible playlist data

Behavior:

- the extractor retries up to 3 times with exponential backoff
- the pipeline continues past per-video failures when possible

## Batch File Problems

Symptoms:

- `Batch file is empty`
- read errors when opening the file
- some lines fail while others succeed

Rules to remember:

- one URL per line
- blank lines are ignored
- lines starting with `#` are ignored

Check:

- file encoding is UTF-8
- the path passed to `yt-study process` is correct
- the file actually contains non-comment URLs

## Output Looks Incomplete

Possible causes:

- provider-side truncation
- `MAX_TOKENS` too low
- transient provider failure
- transcript quality was poor

What to try:

1. re-run the same job
2. increase or unset `MAX_TOKENS`
3. switch to a stronger or longer-context model
<<<<<<< HEAD
4. verify the source video transcript quality on YouTube
=======
4. verify transcript quality on YouTube
>>>>>>> 1fcba69 (update wiki docs)

## Config Seems Ignored

Checks:

1. confirm the file path with `yt-study config-path`
2. make sure you edited `~/.yt-study/config.env`, not a repo-root `.env`
3. check whether a shell environment variable is overriding the file value

Remember:

<<<<<<< HEAD
- environment variables take precedence over file values
=======
- environment variables take precedence over config file values
>>>>>>> 1fcba69 (update wiki docs)

## Terminal or Unicode Issues on Windows

Symptoms:

- Rich output throws `UnicodeEncodeError`
- help or status output fails in legacy consoles

What to try:

1. use Windows Terminal instead of a legacy console host
2. use PowerShell 7 if available
3. switch the current shell to UTF-8:

```powershell
chcp 65001
```

<<<<<<< HEAD
4. ensure your terminal font supports Unicode glyphs
=======
4. ensure the terminal font supports Unicode glyphs
>>>>>>> 1fcba69 (update wiki docs)

## Logs

Default location:

```text
~/.yt-study/logs/
```

Fallback when the home directory is not writable:

```text
./logs/
```

Each session writes a timestamped file:

```text
yt-study-YYYY-MM-DD_HH-MM-SS.log
```

<<<<<<< HEAD
If a command fails and the terminal output is too short, inspect the session log next.
=======
If terminal output is too short to diagnose a failure, inspect the session log next.
>>>>>>> 1fcba69 (update wiki docs)
