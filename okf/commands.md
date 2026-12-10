---
type: Reference
description: Verified build, lint and test commands for the Gemini-API fork, with local results from 2026-12-10.
tags: [commands, build, lint, test]
generated: { by: claude-code, at: 2026-12-10 }
---

# Commands

Results below were observed on the workspace Windows machine on 2026-12-10
(Python 3.11.9, uv 0.13.10, ruff 0.17.6).

| Job | Command | Observed result |
| --- | --- | --- |
| Build | `uv build` | Built `gemini_webapi-2.1.1.post8` sdist and wheel in `dist/` |
| Lint | `ruff check .` | `All checks passed!` |
| Format check | `ruff format --check .` | 1 upstream file would be reformatted (`utils/get_access_token.py`), 37 formatted |
| Type check | `uv run pyright` | Not run |
| Tests | `uv run python -m unittest discover -s tests -p "test_*.py" -v` | Failed to start: `Failed to spawn: python ... Access is denied (os error 5)` |

## Notes

- The test failure is local only. Windows security policy blocked the
  `python.exe` inside the new `.venv`. Run tests in CI or a machine where
  venv executables are allowed.
- `uv build` and `uv run` create `uv.lock` and `.venv`. Neither is
  committed upstream. Delete them after a local run.
- CI in `.github/workflows/pypi-publish.yml` runs `python -m build` and
  publishes to PyPI on `v*.*.*` tags. `github-release.yml` creates a GitHub
  release on the same tags. No CI job runs tests or lint.
- Live tests read `SECURE_1PSID` and `SECURE_1PSIDTS` from the environment
  and skip without them.
