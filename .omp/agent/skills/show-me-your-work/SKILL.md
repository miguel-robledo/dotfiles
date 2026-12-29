---
name: show-me-your-work
description: Use for long or unattended work to keep an auditable decision log. Maintains an append-only TSV of decisions, evidence, and results, then checks it against what actually happened.
disable-model-invocation: false
---

# Show me your work

Keep one append-only TSV log for the run at `decisions.tsv` in the working directory, or `.audit/<task-slug>.tsv` when several efforts share a tree. Leave it out of git unless the user asks to commit it.

## Format

First row:

```text
ts	phase	decision	why	evidence	result
```

One row per decision point, with single-line cells:

- `ts`: ISO8601 timestamp.
- `phase`: workstream, or `start` for the first row of a run.
- `decision`: what was chosen or done, in plain words.
- `why`: the reason in plain words.
- `evidence`: a path, commit SHA, command, or artifact that proves it. Never a paragraph.
- `result`: outcome or predicate state, such as `passed`, `reverted`, `open`, or `INCONCLUSIVE`.

Log forks chosen, units completed with their check result, pivots or reverts, blockers, and gates fixed. Skip trivial actions. Sanitize tabs and newlines, and prefix a cell that starts with `=`, `+`, `-`, or `@` with `'`.

## Audit before handback

- Check every row maps to a real decision or action and every evidence pointer resolves to what the row claims.
- Never edit or delete history. If a row is wrong, append a superseding row with the correction and a resolving pointer.
- For long or risky runs, ask an omp `reviewer` subagent to scan the log for weak evidence, unproven checks, or risky choices.
- In the final reply, give the log path and any unresolved rows. Do not claim verification the log cannot support.

Adapted from pstack's /show-me-your-work.
