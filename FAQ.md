# FAQ

## General

### What is `yt-study`?

`yt-study` is a CLI that converts YouTube videos/playlists into structured Markdown notes using LLMs.

### Is `yt-study` free?

The project is open-source. LLM provider APIs may have usage costs depending on your account plan.

### Which inputs are supported?

- Single YouTube video URL
- YouTube playlist URL
- Text file with one URL per line (batch mode)

## Setup and Configuration

### Where is configuration stored?

- `~/.yt-study/config.env`

Check the active path with:

```bash
yt-study config-path
```

### How do I change model/provider settings?

Run:

```bash
yt-study setup --force
```

You can also edit `DEFAULT_MODEL` and provider keys in `~/.yt-study/config.env`.

### Which API key does a model require?

Common mappings:

- Gemini/Vertex -> `GEMINI_API_KEY`
- OpenAI/GPT -> `OPENAI_API_KEY`
- Claude/Anthropic -> `ANTHROPIC_API_KEY`
- Groq -> `GROQ_API_KEY`
- xAI/Grok -> `XAI_API_KEY`
- Mistral -> `MISTRAL_API_KEY`

## Usage

### How do I process a playlist?

```bash
yt-study process "https://youtube.com/playlist?list=PLAYLIST_ID"
```

### How do I process many URLs at once?

Create a text file and run:

```bash
yt-study process urls.txt
```

Each non-empty non-comment line is treated as an input URL.

### Where are outputs written?

By default to `./output`, or to your configured `OUTPUT_DIR`.

## Troubleshooting

### I see YouTube IP block/rate-limit errors

Try:

1. Wait and retry later.
2. Reduce `MAX_CONCURRENT_VIDEOS` (for example to `1` or `2`).
3. Retry from a different network/IP.

### I get transcript-related errors

Possible causes:

- Transcripts disabled for the video.
- No transcript available in preferred languages.
- Video unavailable/restricted.

What to try:

1. Use `-l en` or set preferred languages.
2. Verify captions exist on YouTube.
3. Try a different video when captions are unavailable.

### I get missing API key errors

Run setup again:

```bash
yt-study setup --force
```

Then verify the key exists in `~/.yt-study/config.env`.

### My output looks incomplete

Common reasons:

- Provider/model output limits.
- Transient provider/network failure.

Try:

1. Re-run the job.
2. Switch to a model with larger context/output capacity.
3. Adjust generation parameters in config (`TEMPERATURE`, `MAX_TOKENS`).

## Output and Integrations

### Can I use notes in Obsidian or Notion?

Yes. Output files are standard Markdown.

- Obsidian: set `OUTPUT_DIR` to your vault path.
- Notion: import or paste Markdown.

### Are other video platforms supported?

Not currently. The pipeline is focused on YouTube.
