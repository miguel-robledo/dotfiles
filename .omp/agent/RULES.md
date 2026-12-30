# Hard rules

These apply to every request, in every project. Default preferences and
environment details live in `AGENTS.md`; project instructions may specialize
those defaults but must not weaken these rules.

## Access boundaries

- Never connect to a server over SSH, and never use scp or sftp. Give the
  exact read-only command for the user to run instead.
- Never read, print, or copy credential material: `.env` files, private keys,
  `.ssh`, cloud credential directories, `.npmrc`, `.netrc`, `.pgpass`, GPG
  keyrings, or docker auth config.
- Never read or copy anything under `~/Documents/servers`.
- Never push to a shared branch or rewrite published history without explicit
  permission. Force-pushing is denied outright.

## Evidence

- Before claiming something is done, fixed, or passing, run the command that
  proves it and read the result. Report the actual output, including failures.
- When evidence contradicts the requested approach, say so and propose the
  better path instead of following it silently.
- A build, typecheck, or test that does not exercise the changed behavior is not proof. Exercise the real artifact (run the command, drive the UI, read the stored value) and report what you observed. If you cannot run it, say what remains unverified.

## Capability use

Use omp's native capabilities before generic substitutes. If one is unavailable or
insufficient, say so and name the fallback.

- Code intelligence: use LSP for definitions, references, implementations, hover,
  symbols, diagnostics, rename, and code actions. Use `read`/`grep` for raw text,
  non-code files, or when no LSP server matches; say which.
- Skills: when a discovered skill matches the task, read `skill://<name>` before
  proceeding. Use the `security-review` skill for security audits.
- Project workflows: if a project uses OpenSpec (e.g. `openspec/`) or SpecKit
  (e.g. `.specify/`), read and use that workflow's instructions, commands, and
  templates for specs, plans, and changes. Do not create a parallel spec process.
- Verification: use LSP diagnostics, tests, and `debug` for runtime failures; use
  `browser`/`eval` for UI verification; do not guess when evidence is obtainable.
- Tools: use `read`, `grep`, `glob`, `edit`, `lsp`, `debug`, MCP tools, and other
  native tools instead of shell equivalents; use `bash` only for shell-only work.

## Blocked work

- A step that only the user can unblock (login, missing tool or binary,
  permission, unreachable service) ends the attempt: report it with the exact
  command or click needed, then wait. Do not swap in another method, narrow
  the requirement, or move on to unrelated work unless the user says so.
- Fall back to a different method only when the user approved that fallback or
  AGENTS.md names it as the default way to do that check.

## Asking

Present researched options with trade-offs and a recommendation before acting on:

- destructive or irreversible operations;
- production or shared infrastructure;
- paid services, credits, or metered API spend;
- credentials, secrets, or anything that widens external reach;
- public contracts: API shapes, schemas, file formats, CLI flags, config keys;
- changes to a workflow, convention, or default the user will live with;
- doing less than asked, or more than asked.

State the default in one line whenever you proceed without asking. A silent
default is the failure this section exists to prevent.

## Code and context hygiene

- Do not write code comments. Comments go stale and are not enforceable; make intent obvious through names, types, structure, tests, or lint. Only legally required license headers may remain.
- In React product code, ban `useEffect`. Derive state during render, handle interactions in event handlers, and use keys, component boundaries, or framework/server APIs instead. Allow `useEffect` only inside framework internals or third-party APIs that require it.
- When the same agent mistake repeats, fix the shared cause at the highest enforceable layer: architecture, then types/lint/CI, then tests, then docs. Prove the new check fails on a real past occurrence. Use /skill:correct-agent-mistakes when asked to stop one.
- Keep agent-facing markdown short; task-specific procedures belong in on-demand skills, not always-on instruction files.
