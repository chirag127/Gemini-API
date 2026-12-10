# Gemini-API (fork)

Fork of `HanaokaYuzu/Gemini-API`. It is a reverse-engineered async Python
wrapper for the Google Gemini web app, published on PyPI as `gemini-webapi`.
The package lives in `src/gemini_webapi/`. A standalone CLI is in `cli.py`.

This file and `okf/` are fork-only. Keep them out of upstream PRs.

## Commands

Requires Python 3.11 or newer. Use `uv` (the venv and `uv.lock` are not
committed; delete them after local runs).

- Build (same as CI `python -m build`):

  ```sh
  uv build
  ```

  Healthy output: `dist/gemini_webapi-<version>.tar.gz` and
  `dist/gemini_webapi-<version>-py3-none-any.whl`. The version comes from
  git tags through `setuptools_scm`, for example `2.1.1.post8`.

- Lint (rules in `pyproject.toml`, line length 100):

  ```sh
  ruff check .
  ruff format --check .
  ```

  Healthy output: `All checks passed!` and `N files already formatted`.
  Upstream currently has 1 file that `ruff format --check` would change
  (`src/gemini_webapi/utils/get_access_token.py`). Do not reformat it here.

- Type check (dev extra): `uv run pyright`.

- Tests (stdlib `unittest`, as set in `.vscode/settings.json`):

  ```sh
  uv run python -m unittest discover -s tests -p "test_*.py" -v
  ```

  Healthy output ends with `OK` or `OK (skipped=N)`. Most tests call the
  live Gemini web app and need `SECURE_1PSID` and `SECURE_1PSIDTS` in the
  environment; without them they skip. `tests/test_save_image.py` uses mocks.

## Constraints

- Fork rules: work on `master` only, keep it synced with `upstream/master`.
  Upstream PRs use a short-lived branch cut from `upstream/master`.
- Never auto-format or lint-fix upstream code. Keep diffs to the change.
- Never commit cookies, `cookies.json`, `GEMINI_COOKIE_PATH` contents or
  real `__Secure-1PSID` values.
- CI (`.github/workflows/`) only builds and publishes on `v*.*.*` tags.
  There is no CI test or lint job.

## Knowledge

See `okf/index.md` for architecture and command notes.
