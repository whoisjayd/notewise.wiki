# Configuration

<<<<<<< HEAD
The runtime configuration is managed by `src/yt_study/core/config.py`.

## Config Sources and Precedence
=======
> Reference for the real runtime config model implemented in `src/yt_study/core/config.py`.

---

## Config Loading Order
>>>>>>> 1fcba69 (update wiki docs)

`Config.__post_init__()` loads settings in this order:

1. `~/.yt-study/config.env`
2. environment variable overrides
3. sync supported provider keys back into `os.environ`

<<<<<<< HEAD
The config file parser supports:

- `KEY=value`
- `# comments`
- quoted values such as `"..."` or `'...'`

=======
>>>>>>> 1fcba69 (update wiki docs)
## Config File Path

```text
~/.yt-study/config.env
```

<<<<<<< HEAD
=======
The parser supports:

- `KEY=value`
- `# comments`
- quoted values such as `"..."` or `'...'`

>>>>>>> 1fcba69 (update wiki docs)
Check the active path:

```bash
yt-study config-path
```

## Supported Runtime Keys

<<<<<<< HEAD
These keys are currently recognized by the config loader and/or CLI:

=======
>>>>>>> 1fcba69 (update wiki docs)
| Key | Purpose | Default |
| --- | --- | --- |
| `DEFAULT_MODEL` | Default LiteLLM model string | `gemini/gemini-2.0-flash` |
| `OUTPUT_DIR` | Default output directory | `./output` |
| `MAX_CONCURRENT_VIDEOS` | Max concurrent videos in the pipeline | `5` |
| `TEMPERATURE` | Default generation temperature | `0.7` |
| `MAX_TOKENS` | Optional generation token cap | unset |
| `GEMINI_API_KEY` | Gemini and Vertex models | unset |
| `OPENAI_API_KEY` | GPT/OpenAI models | unset |
| `ANTHROPIC_API_KEY` | Claude/Anthropic models | unset |
| `GROQ_API_KEY` | Groq models | unset |
| `XAI_API_KEY` | xAI/Grok models | unset |
| `MISTRAL_API_KEY` | Mistral models | unset |

## Example `config.env`

```dotenv
DEFAULT_MODEL=gemini/gemini-2.0-flash
OUTPUT_DIR=./output
MAX_CONCURRENT_VIDEOS=5
TEMPERATURE=0.7
MAX_TOKENS=2500
GEMINI_API_KEY=your_key_here
```

## Provider Mapping

<<<<<<< HEAD
`Config.get_api_key_name_for_model()` currently maps model families like this:
=======
`Config.get_api_key_name_for_model()` maps model families like this:
>>>>>>> 1fcba69 (update wiki docs)

| Model family | Expected key |
| --- | --- |
| `gemini`, `vertex` | `GEMINI_API_KEY` |
| `gpt`, `openai` | `OPENAI_API_KEY` |
| `claude`, `anthropic` | `ANTHROPIC_API_KEY` |
| `groq` | `GROQ_API_KEY` |
| `grok`, `xai` | `XAI_API_KEY` |
| `mistral` | `MISTRAL_API_KEY` |

<<<<<<< HEAD
If the CLI can map the selected model to a provider key and the key is missing, `yt-study process` exits early with a helpful error.

## Values That Are Defaults in Code

These values exist in `Config`, but are not currently loaded from `config.env` as standalone keys:

| Field | Current default | Where it is used |
=======
If the CLI can map the selected model to a provider key and the key is missing, `yt-study process` exits early with a clear error.

---

## Code Defaults That Are Not Yet Config Keys

These values exist in `Config`, but are currently code-level defaults rather than first-class `config.env` keys:

| Field | Current default | Used for |
>>>>>>> 1fcba69 (update wiki docs)
| --- | --- | --- |
| `default_languages` | `["en"]` | transcript preference order |
| `chunk_size` | `4000` | transcript chunking |
| `chunk_overlap` | `200` | chunk overlap |
| `chapter_generation_min_duration` | `3600` | chapter-mode threshold |

<<<<<<< HEAD
Documenting them matters because they shape runtime behavior, but today they are code-level defaults rather than user-configurable file keys.

## Validation Rules

### `MAX_CONCURRENT_VIDEOS`

- parsed as `int`
- invalid values log a warning and fall back to the default

### `TEMPERATURE`

- parsed as `float`
- must remain within `0.0` to `1.0`
- invalid or out-of-range values fall back to `0.7`

### `MAX_TOKENS`

- parsed as `int`
- must be `>= 1`
- invalid or negative values become `None`

## Setup Wizard

The interactive setup wizard lives in `src/yt_study/setup_wizard.py`.

It currently writes:
=======
This distinction matters when updating docs or contributor guidance: these values affect behavior, but they are not presently loaded from `config.env`.

## Validation Rules

| Key | Validation behavior |
| --- | --- |
| `MAX_CONCURRENT_VIDEOS` | Parsed as `int`; invalid values fall back to default |
| `TEMPERATURE` | Parsed as `float`; must stay within `0.0` to `1.0` |
| `MAX_TOKENS` | Parsed as `int`; must be `>= 1` or becomes `None` |

## Setup Wizard

The interactive setup wizard writes:
>>>>>>> 1fcba69 (update wiki docs)

- `DEFAULT_MODEL`
- the selected provider key
- `OUTPUT_DIR`
- `MAX_CONCURRENT_VIDEOS`

Run it with:

```bash
yt-study setup
yt-study setup --force
```

## Environment Overrides

<<<<<<< HEAD
Environment variables win over values in `~/.yt-study/config.env`.
=======
Environment variables override values from `~/.yt-study/config.env`.
>>>>>>> 1fcba69 (update wiki docs)

Example:

```bash
DEFAULT_MODEL=openai/gpt-4o yt-study process "URL"
```

## Operational Notes

<<<<<<< HEAD
- The root `.env` file in the repository is not used by the application runtime.
- `Config` also syncs supported provider keys back into `os.environ` so LiteLLM can access them.
- If you add new provider support in code, update `ALLOWED_KEYS`, `get_api_key_name_for_model()`, and `_sync_env_vars()` together.
=======
- The repository root `.env` is not used by the runtime.
- Supported provider keys are synced back into `os.environ` for LiteLLM.
- If you add provider support in code, update `ALLOWED_KEYS`, `get_api_key_name_for_model()`, and `_sync_env_vars()` together.
>>>>>>> 1fcba69 (update wiki docs)
