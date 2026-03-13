# Configuration

> Reference for the runtime config model implemented in `src/yt_study/core/config.py`.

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
| `DEFAULT_MODEL` | Default LiteLLM model string | `gemini/gemini-2.0-flash` |
| `OUTPUT_DIR` | Default output directory | `./output` |
| `MAX_CONCURRENT_VIDEOS` | Max concurrent video workers | `5` |
| `YOUTUBE_REQUESTS_PER_MINUTE` | Global YouTube request cap | `10` |
| `TEMPERATURE` | Default generation temperature | `0.7` |
| `MAX_TOKENS` | Optional generation token cap | unset |
| `YOUTUBE_USE_OAUTH` | Enable pytubefix OAuth for metadata/playlist calls | `false` |
| `YOUTUBE_SAVE_OAUTH_TOKEN` | Allow OAuth token cache on disk | `false` |
| `YOUTUBE_OAUTH_TOKEN_FILE` | OAuth cache file path | unset |
| `YOUTUBE_AUTO_REFRESH_OAUTH_TOKEN` | Reset stale/invalid token cache and retry once | `true` |
| `GEMINI_API_KEY` | Gemini and Vertex models | unset |
| `OPENAI_API_KEY` | GPT/OpenAI models | unset |
| `ANTHROPIC_API_KEY` | Claude/Anthropic models | unset |
| `GROQ_API_KEY` | Groq models | unset |
| `XAI_API_KEY` | xAI/Grok models | unset |
| `MISTRAL_API_KEY` | Mistral models | unset |
| `COHERE_API_KEY` | Cohere/Command models | unset |
| `DEEPSEEK_API_KEY` | DeepSeek models | unset |

## Example `config.env`

```dotenv
DEFAULT_MODEL=gemini/gemini-2.0-flash
OUTPUT_DIR=./output
MAX_CONCURRENT_VIDEOS=5
YOUTUBE_REQUESTS_PER_MINUTE=10
TEMPERATURE=0.7
# MAX_TOKENS=2500

YOUTUBE_USE_OAUTH=false
YOUTUBE_SAVE_OAUTH_TOKEN=false
# YOUTUBE_OAUTH_TOKEN_FILE=~/.yt-study/youtube_token.json
YOUTUBE_AUTO_REFRESH_OAUTH_TOKEN=true

GEMINI_API_KEY=your_key_here
```

## Provider Mapping

`Config.get_api_key_name_for_model()` maps model families like this:

| Model family | Expected key |
| --- | --- |
| `gemini`, `vertex` | `GEMINI_API_KEY` |
| `gpt`, `openai` | `OPENAI_API_KEY` |
| `claude`, `anthropic` | `ANTHROPIC_API_KEY` |
| `groq` | `GROQ_API_KEY` |
| `grok`, `xai` | `XAI_API_KEY` |
| `mistral` | `MISTRAL_API_KEY` |
| `cohere`, `command` | `COHERE_API_KEY` |
| `deepseek` | `DEEPSEEK_API_KEY` |

If the CLI can map the selected model to a provider key and the key is missing, `yt-study process` exits early with a clear error.

## Validation Rules

| Key | Validation behavior |
| --- | --- |
| `MAX_CONCURRENT_VIDEOS` | Parsed as `int`; invalid values fall back to default |
| `YOUTUBE_REQUESTS_PER_MINUTE` | Parsed as `int`; must be `>= 1` |
| `TEMPERATURE` | Parsed as `float`; must stay within `0.0` to `1.0` |
| `MAX_TOKENS` | Parsed as `int`; must be `>= 1` or becomes `None` |
| OAuth booleans | Accept `1/0`, `true/false`, `yes/no`, `on/off` |

## Setup Wizard

The interactive setup wizard writes:

- `DEFAULT_MODEL`
- the selected provider key
- `OUTPUT_DIR`
- `MAX_CONCURRENT_VIDEOS`
- optional YouTube OAuth settings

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

- The repository root `.env` is not used by runtime.
- OAuth token cache includes an expiry timestamp handled by `pytubefix`.
- Transcript cookies are best-effort; upstream support may change.
- The pipeline stores local cache data in `~/.yt-study/.yt_study_cache.db`.
- Use `--force` to bypass cache-based skips and reprocess videos.
- The CLI prints a Cost Summary table (prompt/completion/total tokens,
  LiteLLM-estimated USD cost, and timings).
