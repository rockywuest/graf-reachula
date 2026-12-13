# AGENTS.md

Instructions for AI coding agents and contributors. Details: `README.md` (English and German).

## Purpose

Count Reachula — a child-friendly Halloween vampire ghost app for the Reachy Mini robot
(`graf_reachula/`, entry point `graf_reachula.main:GrafReachula`), with optional AI talking features.

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"      # Python >= 3.10, pytest
```

## Tests

```bash
pytest -q
```

There is no CI workflow in this repository, so run the tests locally before opening a PR.

## Rules

- Keep behavior child-friendly: spooky, never gore, nothing mean.
- Keep user-facing texts working in English and German (`graf_reachula/texts.py`).
- AI keys and PINs are user settings, never defaults in code.

## Pull requests

- Work on a feature branch, open a pull request against `main`.

## Never

- Commit API keys (xAI, ElevenLabs, Anthropic, OpenAI), PINs or personal data.
