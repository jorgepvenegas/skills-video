---
name: staged-review
description: Review the code that is currently staged in git before committing. Use whenever the user asks to review staged changes, check what's about to be committed, or run a pre-commit review. Looks only at files added with `git add` (the staged index), not unstaged or untracked changes.
---

# Staged Git Review

Review only the changes currently staged in git — the exact content that the next `git commit` will capture.

## Steps

1. Get the list of staged files and a summary:
   - `git diff --cached --stat`
   - If nothing is staged, tell the user "No staged changes to review — stage files with `git add` first." and stop.
2. Get the full staged diff:
   - `git diff --cached`
3. Review that diff only. Do NOT review unstaged or untracked changes.

## What to report

Group findings under these headers; omit a header if it's empty:

- **Bugs / correctness** — logic errors, off-by-one, null/undefined handling, edge cases.
- **Risk** — security issues, secrets or credentials in the diff, data loss, breaking changes.
- **Leftovers** — debug prints, commented-out code, TODOs, stray files staged by accident. These MUST be fixed before commit.
- **Quick wins** — small readability or naming improvements (keep these brief).

For each finding, cite the file and line and give a one-line fix suggestion.

End with a one-line verdict: **Safe to commit**, **Commit with minor fixes**, or **Hold — fix first**.

Then print exactly one final line, on its own, in this exact format:
`VERDICT: PASS` if the staged changes are safe to commit, or `VERDICT: HOLD` if they should be fixed first.

Be concise. Review only what's staged.
