---
type: Architecture
description: Layout of the gemini_webapi package, its client class and the standalone CLI.
tags: [python, architecture, gemini]
generated: { by: claude-code, at: 2026-12-10 }
---

# Architecture

## Package

- `src/gemini_webapi/__init__.py` exports `GeminiClient`, `ChatSession`,
  all exceptions and types, `set_log_level` and `logger`.
- `client.py` defines `GeminiClient(ChatMixin, GemMixin, ResearchMixin)`.
  It is an async client over `curl_cffi.requests.AsyncSession` for
  gemini.google.com. It authenticates with the `__Secure-1PSID` and
  `__Secure-1PSIDTS` cookies, or reads them from a local browser when the
  optional `browser-cookie3` extra is installed.
- `components/`: `chat_mixin.py` (chat list, read, delete), `gem_mixin.py`
  (fetch, create, update, delete Gems), `research_mixin.py` (deep research
  plan, start, poll).
- `types/`: pydantic models such as `ModelOutput`, `Candidate`,
  `AvailableModel`, `Gem`, `ChatHistory`, images, videos and research results.
- `utils/`: access token fetch, cookie rotation (`rotate_1psidts.py`),
  browser cookie loading, file upload, response parsing, citations, logging.
- `constants.py`: endpoints, headers, error codes and the deprecated `Model`
  enum. Models are discovered at init time from the account.

## CLI

`cli.py` wraps the client with subcommands `ask`, `reply`, `list`, `read`,
`models`, `download`, `inspect` and `research send|check|get`. It reads
cookies from `--cookies-json` and writes refreshed cookies back unless
`--no-persist` is set.

## Dependencies

Runtime: `curl-cffi`, `loguru`, `orjson`, `pydantic` (see `pyproject.toml`).
Extras: `browser` (`browser-cookie3`), `dev` (`pyright`, `ruff`, `ty`).
Build backend: setuptools with `setuptools_scm` versions from git tags.
