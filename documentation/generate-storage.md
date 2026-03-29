# Generate storage.md

## When to use

Run when the project persists data to disk (files, JSON, SQLite, etc.) or when agents need rules for schema changes and test isolation.

## Prompt

@[code that reads/writes storage e.g. src/main.py] @[path/to/docs/storage.md if it exists]

Write a concise **storage.md** for this project.

Include:

- **storage location**: path(s), and whether they are relative to CWD, script dir, or config — be explicit
- **how to read and write**: the functions or layer that perform I/O (the “persistence boundary”)
- **data format**: schema of the stored object(s); example minimal JSON or record shape
- **what can go wrong**: corrupt files, wrong types, permissions, partial writes, wrong working directory
- **how to handle errors in data** (current behavior vs recommended pattern: fail fast vs migrate; where validation should live)
- **evolving the format**: optional keys, backward compatibility, normalization/migration in one place, versioning if needed
- **what NOT to do** (e.g. bypassing the I/O layer, tests touching production paths)

Write it for an **AI agent** making changes to this codebase. Be **precise and specific** to this project.

Do not change code unless asked.

## After generating

- Replace generic “storage path” with the actual constant or config key used in code.
- If tests patch storage, cross-link **testing.md** or describe the patch target so it stays consistent.
- After schema changes, ensure **architecture.md** and tests are updated in the same pass (note that in “After generating” for humans).
