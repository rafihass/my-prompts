# Generate cli.md

## When to use

Run when the app has a command-line interface (especially `argparse` or similar) and you need a single doc for how commands are parsed, optional flags, help text, and validation rules.

## Prompt

@[CLI entry file e.g. src/main.py] @[path/to/docs/cli.md if it exists]

Write a concise **cli.md** for this project.

Include:

- how commands work and how they are parsed (describe the parser library and structure: e.g. subcommands, `dest`, dispatch)
- how optional arguments work — use **[EXAMPLE_OPTION]** (e.g. `--due`) with a concrete example command line
- how the CLI is configured: subcommands, positional vs optional args, default help behavior (`-h` / `--help`), and how to add per-subcommand help text
- how to add a **new** command or argument correctly (steps: register parser, validate, dispatch, update tests)
- error handling conventions for invalid CLI input (what must print, when to `return`, no raw tracebacks for user mistakes)
- what NOT to do (mistakes that break tests or UX)

Write it for an **AI agent** making changes to this codebase. Be **precise and specific** to this project.

Do not change code unless asked.

## After generating

- Replace `[EXAMPLE_OPTION]` and example strings with real flags and messages from `[CLI entry file]`.
- Confirm every **exact** user-visible error string in the doc matches `main()` (or the entry module) — tests may assert them verbatim.
- If `prog=` or usage strings are hardcoded, document the intended invocation (`python [path]` vs module run).
