# Development

This page is for contributors working on the codebase itself.

## Repository Layout

```text
yt-study/
  .github/
  scripts/
    hooks/
  src/yt_study/
    cli.py
    setup_wizard.py
    core/
      config.py
      pipeline.py
      llm/
      prompts/
      youtube/
    ui/
      dashboard.py
  tests/
  wiki/
  Makefile
  pyproject.toml
  .pre-commit-config.yaml
```

## Setup

Clone and initialize the wiki submodule:

```bash
git clone https://github.com/whoisjayd/yt-study.git
cd yt-study
git submodule update --init --recursive
```

Install locked dependencies:

```bash
make sync
```

Install hooks:

```bash
make hooks-install
```

## Tooling

The repo uses:

- `uv` for dependency management and command execution
- `hatchling` for builds
- `pytest` and `pytest-asyncio` for tests
- `ruff` for formatting and linting
- `mypy` for type checking
- `bandit` for security checks
- `deptry` for dependency hygiene
- `pre-commit` for local hooks

## Common Commands

Quick validation:

```bash
make quick
```

CI-equivalent validation:

```bash
make ci
```

Auto-fix flow:

```bash
make verify
```

Coverage:

```bash
make test-cov
```

Full target list:

```bash
make help
```

## Architectural Rules

### Keep `core/` UI-free

Do not import Rich, console rendering, or dashboard code into `src/yt_study/core/`.

### Keep blocking network I/O off the event loop

`pytubefix` and `youtube-transcript-api` calls are blocking and must stay behind `asyncio.to_thread(...)`.

### Preserve event-driven pipeline boundaries

`CorePipeline` reports progress through `PipelineEvent`. The CLI converts those events into UI updates.

### Respect config invariants

If you add a new provider key, update:

- `Config.ALLOWED_KEYS`
- `Config.get_api_key_name_for_model()`
- `Config._sync_env_vars()`

### Keep docs grounded in code

Do not document keys, paths, or options that are not implemented.

## Test Layout

- `tests/test_cli.py`: CLI command behavior
- `tests/test_config.py`: config/env parsing
- `tests/test_setup_wizard.py`: wizard prompts and file writing
- `tests/test_ui.py`: dashboard rendering/state
- `tests/test_llm/`: generation and provider wrappers
- `tests/test_pipeline/`: orchestration and event emission
- `tests/test_youtube/`: URL parsing, transcripts, metadata, playlists

## Documentation Workflow

The `wiki/` directory is a Git submodule. Documentation changes may require updating:

- root docs such as `README.md`, `CONTRIBUTING.md`, `AGENTS.md`
- wiki pages inside `wiki/`

When adding a new wiki page:

1. create the page under `wiki/`
2. link it from `wiki/Home.md`
3. update `README.md` if it belongs in the main docs map

## Git Hooks

Hooks configured in `.pre-commit-config.yaml` include:

- repo hygiene checks
- Ruff formatting and linting
- Bandit
- mypy
- deptry
- pytest on pre-push
- conventional commit checks
- single-line commit message enforcement via `scripts/hooks/check-single-line-commit.sh`

Run all hooks manually:

```bash
make hooks-run
```

## CI and Release

Current workflows:

- `ci-main.yml`: validation plus test matrix
- `pr-gate.yml`: PR checks
- `release.yml`: validate, build, publish to PyPI, create release

The PR template also expects:

- local `make ci`
- tests updated
- docs updated

## Local Manual Testing Ideas

- run `yt-study setup --force`
- run `yt-study process` against a known public video
- run against a playlist
- run against a batch file with comments and blank lines
- verify output paths for both chapter mode and standard mode
- inspect logs under `~/.yt-study/logs`
