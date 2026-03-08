# Installation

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

```bash
pip install yt-study
```

Verify:

```bash
yt-study version
```

### Option 2: Run or Install with `uv`

Run without a permanent install:

```bash
uvx yt-study --help
```

Install as a reusable tool:

```bash
uv tool install yt-study
```

### Option 3: Install from Source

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

Contributor install with hooks:

```bash
make install-dev
```

---

## First Run

Create the runtime config file:

```bash
yt-study setup
```

This creates:

```text
~/.yt-study/config.env
```

The setup wizard currently asks for:

- provider/model
- provider API key
- output directory
- max concurrent videos

## Runtime Config Location

The application does **not** read a project-root `.env` file automatically.

The runtime config location is:

```text
~/.yt-study/config.env
```

Confirm it with:

```bash
yt-study config-path
```

## Windows Notes

| Issue | Recommendation |
| --- | --- |
| Legacy console encoding | Prefer Windows Terminal or PowerShell 7 |
| Unicode/Rich output errors | Switch to UTF-8 with `chcp 65001` |
| PATH issues | Check your Python scripts path or `uv` tool path |

## Troubleshooting Installation

### `yt-study` not found

Make sure your scripts/tool bin directory is on `PATH`.

- Windows: `%APPDATA%\\Python\\Python3x\\Scripts` or the `uv` tool install path
- Linux/macOS: `~/.local/bin`

### Dependency installation fails

Check:

- Python version is at least 3.10
- `uv` is installed if you are using `make` targets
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
