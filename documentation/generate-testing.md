# Generate testing.md

## When to use

Run after you have a test suite and main application code, or when onboarding agents/developers on how tests are written and run. Use when test layout, fixtures, or CLI/output assertions need documenting.

## Prompt

@[path/to/main/or/package] @[path/to/test/file/or/tests/dir] @[path/to/docs/testing.md if it exists]

Write a concise **testing.md** guide for this project.

Include:

- how to run tests (commands from repo root; prefer `python -m pytest` if applicable)
- the fixture pattern used for isolation (describe how [STORAGE_PATH_OR_GLOBAL] is patched, temp dirs, autouse if any)
- naming conventions for test functions
- what to test: standard cases, edge cases, boundaries — with a short **purpose** note per category (what risk each category catches)
- what NOT to do (common mistakes specific to this codebase)
- one example of a good test with a short explanation of **why** it is good (assertions + setup)
- optional: if tests assert exact user-facing strings, say so and list the convention

Write it for an **AI agent** that will write tests for this codebase. Be **precise and specific** to this project, not generic pytest advice.

Do not change application code unless asked.

## After generating

- Replace bracketed paths with real paths (`src/…`, `tests/…`).
- Verify run commands match this repo’s tooling (venv, `pytest` on PATH vs `python -m pytest`).
- If the fixture name or patch target differs (e.g. module path), fix the doc to match actual imports.
- Add or fix links to the real persistence file and any env vars the tests rely on.
