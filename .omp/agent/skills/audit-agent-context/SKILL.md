---
name: audit-agent-context
description: Use when the user asks to prune agent-facing markdown or clean up code comments, or runs /skill:audit-agent-context. Converts enforceable prose into checks, removes narrating comments and stale instructions, and keeps only judgment and external constraints.
disable-model-invocation: false
---

# Audit Agent Context

## Scope

- User-named files or diff; otherwise the project's `AGENTS.md`, `.omp/RULES.md`, `.omp/skills/*/SKILL.md`, and comments in the current diff.

## Inventory and classify

- Record each docs file and byte size; for comments, list changed hunks.
- Classify each claim/comment as:
  - restates code/types/scripts: delete;
  - mechanically enforceable: convert;
  - irreducible judgment/operational/security: keep concise or keep until a real check exists;
  - external constraint/public API: keep.

## Enforce then delete

- Convert enforceable claims into the smallest type, lint, CI check, or behavior test in the project; prove it fails on the old violation and passes on the fixed tree, then delete the replaced prose.
- Keep security/operational/policy guardrails until a real passing check covers them.
- Do not move prose into another file; task-specific judgment goes in an on-demand skill.

## Comments

- Delete comments that narrate code or justify a workaround.
- Keep license headers, public API doc comments, external links, and constraints code cannot express.
- For a comment claiming a constraint (`do not remove`, `do not change`, etc.), trace the symbol/history; encode it as a guard when possible, otherwise keep only the shortest factual constraint or delete it if false/ambiguous.

## Fresh-eyes comment check

- If comments changed, spawn the existing OMP `reviewer` subagent read-only on the diff with the keep list above.
- Accept only findings that identify a real lost constraint or missed workaround; reject style nits and scope creep.
- Fix accepted findings and rerun the reviewer once.

## Reply

Before/after byte counts and files, claims converted to checks with proof commands, comments deleted/kept and why, and any unenforced constraints. No unproven enforcement claims.

Adapted from pstack's /no-prose and /no-comments.
