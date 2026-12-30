---
name: audit-agent-context
description: Use when the user asks to prune agent-facing markdown or clean up code comments, or runs /skill:audit-agent-context. Converts enforceable prose into checks, removes code comments and stale instructions, and keeps only judgment and external constraints.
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

- Delete all code comments. Keep only legally required license headers.
- For a comment claiming a constraint (`do not remove`, `do not change`, etc.) or documenting a public API, trace the symbol/history; encode the constraint in a type, lint, test, or error message and move public API documentation to real docs or types. Delete the comment.
- If a constraint cannot yet be encoded, delete the comment and report the unenforced constraint as open work; do not keep it in code.

## Fresh-eyes comment check

- If comments changed, spawn the existing OMP `reviewer` subagent read-only on the diff with the ban rule and license-header exception.
- Accept only findings of a missing legally required license header or an unencoded constraint; reject style nits and scope creep.
- Fix accepted findings and rerun the reviewer once.

## Reply

Before/after byte counts and files, claims converted to checks with proof commands, comments deleted (retained license headers only), unenforced constraints, and no unproven enforcement claims.

Adapted from pstack's /no-prose and /no-comments.
