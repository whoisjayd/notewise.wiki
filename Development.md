# Development

<<<<<<< HEAD
This page is for contributors working on the codebase itself.
=======
> Contributor guide for working on the codebase, local tooling, tests, and docs workflow.

---
>>>>>>> 1fcba69 (update wiki docs)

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

<<<<<<< HEAD
## Setup
=======
## Quick Setup
>>>>>>> 1fcba69 (update wiki docs)

Clone and initialize the wiki submodule:

```bash
git clone https://github.com/whoisjayd/yt-study.git
cd yt-study
git submodule update --init --recursive
```

<<<<<<< HEAD
Install locked dependencies:
=======
Install dependencies:
>>>>>>> 1fcba69 (update wiki docs)

```bash
make sync
```

Install hooks:

```bash
make hooks-install
```

<<<<<<< HEAD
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
=======
## Tooling Stack

| Tool | Role |
| --- | --- |
| `uv` | dependency management and command runner |
| `hatchling` | builds |
| `pytest` | test execution |
| `pytest-asyncio` | async test support |
| `ruff` | formatting and linting |
| `mypy` | type checking |
| `bandit` | security scanning |
| `deptry` | dependency hygiene |
| `pre-commit` | local Git hook orchestration |

## Common Commands

| Command | Purpose |
| --- | --- |
| `make sync` | install locked dependencies |
| `make quick` | fast validation |
| `make ci` | CI-equivalent validation |
| `make verify` | autofix + full quality pass |
| `make test-cov` | coverage run |
| `make help` | full target list |
>>>>>>> 1fcba69 (update wiki docs)

## Architectural Rules

### Keep `core/` UI-free

Do not import Rich, console rendering, or dashboard code into `src/yt_study/core/`.

### Keep blocking network I/O off the event loop

`pytubefix` and `youtube-transcript-api` calls are blocking and must stay behind `asyncio.to_thread(...)`.

<<<<<<< HEAD
### Preserve event-driven pipeline boundaries

`CorePipeline` reports progress through `PipelineEvent`. The CLI converts those events into UI updates.

### Respect config invariants

If you add a new provider key, update:
=======
### Preserve event-driven boundaries

`CorePipeline` reports progress through `PipelineEvent`; the CLI is responsible for converting events into UI updates.

### Respect config invariants

If you add a provider key, update:
>>>>>>> 1fcba69 (update wiki docs)

- `Config.ALLOWED_KEYS`
- `Config.get_api_key_name_for_model()`
- `Config._sync_env_vars()`

<<<<<<< HEAD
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
=======
### Keep docs grounded in implemented behavior

Do not document keys, paths, or options that do not exist in the code.

---

## Test Layout

| Location | Focus |
| --- | --- |
| `tests/test_cli.py` | CLI command behavior |
| `tests/test_config.py` | config parsing and env overrides |
| `tests/test_setup_wizard.py` | wizard prompt/save flow |
| `tests/test_ui.py` | dashboard rendering and state |
| `tests/test_llm/` | generator and provider behavior |
| `tests/test_pipeline/` | orchestration and event emission |
| `tests/test_youtube/` | parser, transcript, metadata, playlist behavior |

## Documentation Workflow

The `wiki/` directory is a Git submodule. Documentation work may touch:

- root docs such as `README.md`, `CONTRIBUTING.md`, and `AGENTS.md`
- wiki pages inside `wiki/`

When adding a wiki page:

1. create the page inside `wiki/`
2. link it from `wiki/Home.md`
3. update the README docs map if it belongs in the public docs surface

## Git Hooks

Configured through `.pre-commit-config.yaml`:
>>>>>>> 1fcba69 (update wiki docs)

- repo hygiene checks
- Ruff formatting and linting
- Bandit
- mypy
- deptry
- pytest on pre-push
- conventional commit checks
- single-line commit message enforcement via `scripts/hooks/check-single-line-commit.sh`

<<<<<<< HEAD
Run all hooks manually:
=======
Run them manually:
>>>>>>> 1fcba69 (update wiki docs)

```bash
make hooks-run
```

## CI and Release

Current workflows:

- `ci-main.yml`: validation plus test matrix
- `pr-gate.yml`: PR checks
<<<<<<< HEAD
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
=======
- `release.yml`: validate, build, publish to PyPI, create GitHub release

The PR template expects:

- local `make ci`
- tests updated where appropriate
- docs updated for behavior or workflow changes

## Manual Testing Ideas

- run `yt-study setup --force`
- process a known public video
- process a playlist
- process a batch file with comments and blank lines
- verify both standard output and chapter-mode output paths
>>>>>>> 1fcba69 (update wiki docs)
- inspect logs under `~/.yt-study/logs`
