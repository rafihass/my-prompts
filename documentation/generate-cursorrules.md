# Generate Cursor rules (.cursor/rules/*.mdc)

## When to use

Run when you want reusable **Cursor** project rules: one always-on rule plus optional scoped rules (tests, CLI, storage). Use after core docs exist so rules can point to them.

## Prompt

@[.cursor/rules/general.mdc or empty] @[docs/architecture.md] @[docs/testing.md] @[docs/cli.md] @[docs/storage.md]

Write concise **Cursor rule file(s)** for this project.

**Always-on rule** (e.g. `.cursor/rules/general.mdc`):

- YAML frontmatter: `description`, `alwaysApply: true`
- what the project is (2–3 sentences)
- table: where docs live and **when to read** each
- **Always do** / **Never do** (behavioral)
- commit conventions
- error/validation conventions aligned with the real entrypoint

**Optional scoped rules** (examples — adjust names/globs):

- `testing.mdc`: `globs: ["tests/**"]`, `alwaysApply: false` — testing.md reminders, fixture pattern, top “never do” bullets
- `storage.mdc`: `globs` for `[SRC_GLOB]` and `tests/**` — storage.md reminders
- `cli.mdc`: `globs: src/**` — cli.md reminders

Keep each scoped file a **short reminder**, not a full guide; link to docs by path.

Use **markdown** with clear sections. Match Cursor `.mdc` frontmatter format.

## After generating

- Set `globs` to match this repo’s layout (`src/`, `tests/`, monorepo packages, etc.).
- Ensure `alwaysApply: true` only on the one global rule file.
- Deduplicate: if something lives in **testing.mdc**, don’t repeat paragraphs in **general.mdc** — reference instead.
- Re-read **docs/** so “Never do” lines match actual enforced conventions.
