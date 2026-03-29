# Generate tests

## When to use

Run when adding a feature, fixing a bug, or when coverage for a module is missing. Pair with **generate-testing.md** if test conventions are not documented yet.

## Prompt

@[module under test e.g. src/main.py] @[existing test file e.g. tests/test_main.py] @[docs/testing.md if it exists]

Add or extend **automated tests** for this project.

Requirements:

- Match existing test style in **[existing test file]** (naming, fixtures, imports, assertion style).
- Respect isolation rules: **[DESCRIBE FIXTURE OR PATCH — e.g. patch storage path to tmp]** — do not touch real user data paths.
- Cover:
  - **standard** behavior for public functions/CLI
  - **edge cases** called out in **[module]** or docs (invalid input, empty state)
  - **boundaries** where relevant (first/last index, min/max, format validation)
- For CLI: use **`sys.argv` patching** and **`capsys`** (or the project’s standard) to assert output; assert **exact** strings only if the project already does.
- Keep changes **minimal**: tests only unless a small hook in production code is required (ask first).

Do not weaken existing tests. Run tests mentally or list commands to run locally.

## After generating

- Run: `[TEST_COMMAND e.g. python -m pytest tests -v]` and fix failures.
- If new user-visible strings are asserted, sync **docs/cli.md** and any snapshot docs.
- Remove duplicate tests that differ only by trivial data unless they catch a distinct bug class.
