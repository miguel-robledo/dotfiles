---
name: correct-agent-mistakes
description: Use when the user asks to stop a mistake agents keep repeating in a repo, or runs /skill:correct-agent-mistakes. Finds mistake classes from history, adds the highest enforceable guard, proves it catches a real occurrence, and records rule-to-guard pairs.
---

# Correct Agent Mistakes

## Find mistake classes

- Read recent commits, reverts, review comments, existing agent instructions (`AGENTS.md`, `.omp/RULES.md`, `.omp/skills/`), and comments that explain workarounds.
- Include any user-named mistake and search for at least one earlier occurrence.
- A class needs two occurrences. With only one occurrence, report it and stop unless the user explicitly asks for a preventive guard.
- Group and rank classes by recurrence.

## Fix each class at the highest working level, in order

1. **Architecture/design.** One owner for state, one supported path; remove the old API/example and dead code agents copy; make the wrong call or import impossible.
2. **Types/compiler or lint/CI.** Make the bad state unrepresentable, or add a check whose error names the replacement (file, type, or function). For an already-widespread pattern, fail only when a change adds more.
3. **Behavior test.** Assert user-observable behavior, not internals.
4. **Docs/rules last.** Only for irreducible judgment; add at most one concise line to `AGENTS.md` or `.omp/RULES.md`.

## Prove every guard

- Reproduce the old violation (scratch file, reverted hunk, or equivalent) and show the new check fails with the intended message; then show it passes on the fixed tree.
- For architectural removal, show the old path is gone (compile/type failure or search with no remaining callers) and run the relevant behavior check.
- Never claim enforcement without observing the guard fail on a real occurrence.
- Run the narrow check for touched files and its existing tests.

Do not commit unless asked. If asked, make one commit per mistake class.

## Record rule-to-guard pairs

- If the repo has `AGENTS.md`, maintain a short table `Rule | Enforced by` there and remove rows whose guard is gone.
- If there is no `AGENTS.md`, report the pairs in the reply; do not create a file just for the table.

## Reply format

For each class: evidence, chosen level, why a higher level did not work, guard proof (failure and pass commands/output), files changed, and remaining unguarded classes.

Adapted from pstack's /correct.
