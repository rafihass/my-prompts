# Broad code review

## When to use

Run before a release, before merging a large PR, or when you want a single pass over correctness, edge cases, and maintainability without a narrow feature scope.

## Prompt

@[paths or @whole repo — e.g. src/ tests/ docs/]

Perform a **broad code review** of this project.

Cover:

- **Correctness**: logic bugs, off-by-one, error paths, resource cleanup
- **Edge cases**: empty inputs, invalid user input, missing files, malformed data
- **API/CLI contracts**: breaking changes to public commands, config, or stored formats
- **Tests**: gaps vs stated behavior; flaky patterns; missing boundary cases
- **Docs**: drift between README and code; missing “how to run” or architecture notes
- **Security/safety** (at appropriate depth for the project): injection, secrets, unsafe paths

Output:

1. **Summary** (short)
2. **Issues** grouped by severity: must-fix / should-fix / nice-to-have
3. **Concrete suggestions** (file/function-level where possible)

Do **not** rewrite the whole codebase unless asked; prefer actionable findings.

## After generating

- Triage: turn “must-fix” items into issues or patches.
- Re-run focused review prompts on specific modules if the broad review surfaced hot spots.
- Update **docs/** if the review found contract or runbook drift.
