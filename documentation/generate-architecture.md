# Generate architecture.md

## When to use

Run this when starting a new project or after significant restructuring.

## Prompt

@[main code files] @[test files] @README.md

(Replace `@…` paths with your repo’s real paths, or use placeholders: `[MAIN_PACKAGE_OR_ENTRY]`, `[TEST_ROOT]`, `[README]`.)

Write a concise **architecture.md** file for this project.
Include:

- what the project does (2-3 sentences)
- the folder structure with explanation of each file/folder
- the data model (what the main data object looks like)
- the main functions and what they do
- how to run the project
- how to run the tests

Write it for an AI agent that will be making changes to this
codebase — it needs to understand the project quickly and
completely. Be precise, not verbose.

## After generating

- Replace README.md row with: "Human-facing overview only.
  Do not use as reference for behavior — always use
  **[MAIN_ENTRY_FILE]** as source of truth."
- Add to "Notes for agents": "Every new function or behavior
  change must have corresponding tests."
- Fill **[MAIN_ENTRY_FILE]** and paths so they match imports and entrypoints.
