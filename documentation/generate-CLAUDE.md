# Generate CLAUDE.md

## When to use

Run for repos used with **Claude Code** (terminal agent, full repo access). Best after `architecture.md`, test commands, and agent rules are stable.

## Prompt

@[CLAUDE.md or empty] @[docs/architecture.md] @[README.md] @[requirements or package manifest]

Write a concise **CLAUDE.md** at the repository root for **Claude Code**.

Include:

- what this project is (2–3 sentences); name the **source of truth** for behavior (e.g. `[MAIN_ENTRY_FILE]`, not README alone)
- how to set up the environment: **venv**, install dependencies — use placeholders `[SHELL_SETUP]` for OS-specific notes (e.g. Git Bash on Windows: `source .venv/Scripts/activate`)
- how to run the CLI or main app (working directory matters if paths are relative — say so)
- how to run tests (prefer `python -m pytest` / `python -m unittest` as appropriate)
- where **docs** are and when to read them (short table)
- **behavioral rules**: always do / never do (sync with project conventions)
- **commit conventions**

Be **precise and specific** to this project.

## After generating

- Fill `[MAIN_ENTRY_FILE]` and real run examples (`python [path]` or `python -m [module]`).
- Verify venv paths: Windows Git Bash uses `.venv/Scripts/activate`; Unix uses `.venv/bin/activate` — document the one(s) your team uses.
- If the project is not Python, replace venv/pytest sections with the actual toolchain (Node, Rust, etc.).
