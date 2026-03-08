# Installation

`yt-study` requires Python 3.10 or newer.

## Option 1: Install from PyPI

```bash
pip install yt-study
```

Verify:

```bash
yt-study version
```

## Option 2: Run or Install with uv

Run without a permanent install:

```bash
uvx yt-study --help
```

Install as a tool:

```bash
uv tool install yt-study
```

## Option 3: Install from Source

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

Contributor setup with hooks:

```bash
make install-dev
```

## First Run

Create the runtime config file:

```bash
yt-study setup
```

This creates:

```text
~/.yt-study/config.env
```

The setup wizard currently prompts for:

- provider/model
- provider API key
- output directory
- max concurrent videos

## Where Config Lives

The application does not read a project-root `.env` file. The runtime config location is:

```text
~/.yt-study/config.env
```

You can confirm the active path with:

```bash
yt-study config-path
```

## Windows Notes

- Use PowerShell, PowerShell 7, or Windows Terminal when possible.
- If your terminal is using a legacy code page and Rich output fails with Unicode errors, switch to UTF-8 mode:

```powershell
chcp 65001
```

See [Troubleshooting](Troubleshooting) for terminal-specific notes.

## Troubleshooting Installation

### `yt-study` not found

Make sure your scripts/tool bin directory is on `PATH`.

- Windows: `%APPDATA%\\Python\\Python3x\\Scripts` or the `uv` tool install path
- Linux/macOS: `~/.local/bin`

### Dependency installation fails

Check:

- Python version is at least 3.10
- `uv` is installed if you are using `make` targets that depend on it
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
