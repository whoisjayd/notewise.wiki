# Configuration

> Reference for the real runtime config model implemented in `src/yt_study/core/config.py`.

---

## Config Loading Order

`Config.__post_init__()` loads settings in this order:

1. `~/.yt-study/config.env`
2. environment variable overrides
3. sync supported provider keys back into `os.environ`

## Config File Path

```text
~/.yt-study/config.env
```

The parser supports:

- `KEY=value`
- `# comments`
- quoted values such as `"..."` or `'...'`

Check the active path:

```bash
yt-study config-path
```

## Supported Runtime Keys

| Key | Purpose | Default |
| --- | --- | --- |
| `DEFAULT_MODEL` | Default LiteLLM model string | `gemini/gemini-2.5-flash` |
| `OUTPUT_DIR` | Default output directory | `./output` |
| `MAX_CONCURRENT_VIDEOS` | Max concurrent videos in the pipeline | `5` |
| `YOUTUBE_REQUESTS_PER_MINUTE` | Global YouTube request cap | `10` |
| `TEMPERATURE` | Default generation temperature | `0.7` |
| `MAX_TOKENS` | Optional generation token cap | unset |
| `GEMINI_API_KEY` | Gemini and Vertex models | unset |
| `OPENAI_API_KEY` | GPT/OpenAI models | unset |
| `ANTHROPIC_API_KEY` | Claude/Anthropic models | unset |
| `GROQ_API_KEY` | Groq models | unset |
| `XAI_API_KEY` | xAI/Grok models | unset |
| `MISTRAL_API_KEY` | Mistral models | unset |
| `COHERE_API_KEY` | Cohere models | unset |
| `DEEPSEEK_API_KEY` | DeepSeek models | unset |

## Example `config.env`

```dotenv
DEFAULT_MODEL=gemini/gemini-2.5-flash
OUTPUT_DIR=./output
MAX_CONCURRENT_VIDEOS=5
YOUTUBE_REQUESTS_PER_MINUTE=10
TEMPERATURE=0.7
# MAX_TOKENS=2500
GEMINI_API_KEY=your_key_here
```

## Provider Mapping

`Config.get_api_key_name_for_model()` maps model families like this:

| Model family | Expected key |
| --- | --- |
| `gemini`, `vertex` | `GEMINI_API_KEY` |
| `gpt`, `openai`, `o1`, `o3`, `o4` | `OPENAI_API_KEY` |
| `claude`, `anthropic` | `ANTHROPIC_API_KEY` |
| `groq` | `GROQ_API_KEY` |
| `grok`, `xai` | `XAI_API_KEY` |
| `mistral` | `MISTRAL_API_KEY` |
| `cohere`, `command` | `COHERE_API_KEY` |
| `deepseek` | `DEEPSEEK_API_KEY` |

If the CLI can map the selected model to a provider key and the key is missing, `yt-study process` exits early with a clear error.

---

## Code Defaults That Are Not Yet Config Keys

These values exist in `Config`, but are currently code-level defaults rather than first-class `config.env` keys:

| Field | Current default | Used for |
| --- | --- | --- |
| `default_languages` | `["en"]` | transcript preference order |
| `chunk_size` | `4000` | transcript chunking |
| `chunk_overlap` | `200` | chunk overlap |
| `chapter_generation_min_duration` | `3600` | chapter-mode threshold |

This distinction matters when updating docs or contributor guidance: these values affect behavior, but they are not presently loaded from `config.env`.

## Validation Rules

| Key | Validation behavior |
| --- | --- |
| `MAX_CONCURRENT_VIDEOS` | Parsed as `int`; invalid values fall back to default |
| `TEMPERATURE` | Parsed as `float`; must stay within `0.0` to `1.0` |
| `MAX_TOKENS` | Parsed as `int`; must be `>= 1` or becomes `None` |

## Setup Wizard

The interactive setup wizard writes:

- `DEFAULT_MODEL`
- the selected provider key
- `OUTPUT_DIR`
- `MAX_CONCURRENT_VIDEOS`

The setup model table is intentionally strict for non-technical users:

- native provider models only
- deprecated models hidden
- non-text models hidden
- curated stable fallback lists used when LiteLLM discovery is unavailable or incomplete
- strips removed legacy YouTube auth keys from older config files on save

Run it with:

```bash
yt-study setup
yt-study setup --force
```

## Environment Overrides

Environment variables override values from `~/.yt-study/config.env`.

Example:

```bash
DEFAULT_MODEL=openai/gpt-4o yt-study process "URL"
```

## Operational Notes

- The repository root `.env` is not used by the runtime.
- Supported provider keys are synced back into `os.environ` for LiteLLM.
- Legacy YouTube OAuth and cookie-era config keys are ignored by current runtime.
- `yt-study` supports public or unlisted YouTube access paths.
- The pipeline stores local cache data in `~/.yt-study/.yt_study_cache.db`.
- Use `--force` to bypass cache-based skips and reprocess videos.
- The CLI prints a Cost Summary table for successful runs with prompt/completion/total
  tokens, LiteLLM-estimated USD cost, and timings.
- If you add provider support in code, update `ALLOWED_KEYS`, `get_api_key_name_for_model()`, and `_sync_env_vars()` together.
