# Installation

<<<<<<< HEAD
`yt-study` requires Python 3.10 or newer.

## Option 1: Install from PyPI
=======
> Install `yt-study`, create the runtime config, and verify the CLI is ready to process videos.

---

## Requirements

| Requirement | Value |
| --- | --- |
| Python | 3.10 or newer |
| Recommended tool | `uv` |
| Package source | PyPI or GitHub source checkout |

## Installation Paths

### Option 1: Install from PyPI
>>>>>>> 1fcba69 (update wiki docs)

```bash
pip install yt-study
```

Verify:

```bash
yt-study version
```

<<<<<<< HEAD
## Option 2: Run or Install with uv
=======
### Option 2: Run or Install with `uv`
>>>>>>> 1fcba69 (update wiki docs)

Run without a permanent install:

```bash
uvx yt-study --help
```

<<<<<<< HEAD
Install as a tool:
=======
Install as a reusable tool:
>>>>>>> 1fcba69 (update wiki docs)

```bash
uv tool install yt-study
```

<<<<<<< HEAD
## Option 3: Install from Source
=======
### Option 3: Install from Source
>>>>>>> 1fcba69 (update wiki docs)

Clone the repo and initialize the wiki submodule:

```bash
git clone https://github.com/whoisjayd/yt-study.git
cd yt-study
git submodule update --init --recursive
```

Install dependencies:

```bash
make sync
```

Optional editable install:

```bash
make install
```

<<<<<<< HEAD
Contributor setup with hooks:
=======
Contributor install with hooks:
>>>>>>> 1fcba69 (update wiki docs)

```bash
make install-dev
```

<<<<<<< HEAD
=======
---

>>>>>>> 1fcba69 (update wiki docs)
## First Run

Create the runtime config file:

```bash
yt-study setup
```

This creates:

```text
~/.yt-study/config.env
```

<<<<<<< HEAD
The setup wizard currently prompts for:
=======
The setup wizard currently asks for:
>>>>>>> 1fcba69 (update wiki docs)

- provider/model
- provider API key
- output directory
- max concurrent videos

<<<<<<< HEAD
## Where Config Lives

The application does not read a project-root `.env` file. The runtime config location is:
=======
## Runtime Config Location

The application does **not** read a project-root `.env` file automatically.

The runtime config location is:
>>>>>>> 1fcba69 (update wiki docs)

```text
~/.yt-study/config.env
```

<<<<<<< HEAD
You can confirm the active path with:
=======
Confirm it with:
>>>>>>> 1fcba69 (update wiki docs)

```bash
yt-study config-path
```

## Windows Notes

<<<<<<< HEAD
- Use PowerShell, PowerShell 7, or Windows Terminal when possible.
- If your terminal is using a legacy code page and Rich output fails with Unicode errors, switch to UTF-8 mode:

```powershell
chcp 65001
```

See [Troubleshooting](Troubleshooting) for terminal-specific notes.
=======
| Issue | Recommendation |
| --- | --- |
| Legacy console encoding | Prefer Windows Terminal or PowerShell 7 |
| Unicode/Rich output errors | Switch to UTF-8 with `chcp 65001` |
| PATH issues | Check your Python scripts path or `uv` tool path |
>>>>>>> 1fcba69 (update wiki docs)

## Troubleshooting Installation

### `yt-study` not found

Make sure your scripts/tool bin directory is on `PATH`.

- Windows: `%APPDATA%\\Python\\Python3x\\Scripts` or the `uv` tool install path
- Linux/macOS: `~/.local/bin`

### Dependency installation fails

Check:

- Python version is at least 3.10
<<<<<<< HEAD
- `uv` is installed if you are using `make` targets that depend on it
=======
- `uv` is installed if you are using `make` targets
>>>>>>> 1fcba69 (update wiki docs)
- the active virtual environment is the one you expect

### Editable install is not picked up

Re-run:

```bash
make install
```

or:

```bash
uv pip install -e .
```
