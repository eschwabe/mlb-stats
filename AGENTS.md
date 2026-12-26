# AGENTS.md

Guidance for coding agents working in this repository.

## Overview

Command-line tool and small library that reads MLB game stats from the public Stats API (`statsapi.mlb.com`). The runtime uses only the Python standard library, on Python 3.10 and later.

## Commands

```bash
make venv        # create .venv with the dev tools; run once
make check       # ruff, mypy --strict and pytest, the same checks as CI
make test        # pytest only
make format      # ruff autofix and format
.venv/bin/python -m pytest tests/test_games.py -k pick   # a subset of the tests
```

## Layout

- `mlb_stats/api.py`: HTTP client. `get_json` is the only function that touches the network.
- `mlb_stats/games.py`: game status helpers and `pick_game`, which chooses the game to show.
- `mlb_stats/formatting.py`: tables and text summaries.
- `mlb_stats/cli.py`: argument parsing and the `--follow` loop.
- `mlb_stats/__init__.py`: the public API, listed in `__all__`.
- `mlb_game_stats.py`: wrapper that keeps the old single-file command working.

## Conventions

- Don't add runtime dependencies. Dev tools go in the `dev` extra in `pyproject.toml`.
- Package code must pass mypy in strict mode.
- Tests must stay offline. Use the `http` fixture in `tests/conftest.py`, which replaces `urllib.request.urlopen`.
- When the supported Python versions change, update `requires-python`, the classifiers, the ruff and mypy targets, the CI matrix and the README together.

## Pitfalls

- The API reports innings pitched in baseball notation: `"5.1"` means 5 1/3 innings.
- API fields are often missing before a game starts, so read them defensively.

Changes to `main` go through a pull request.
