# Global working notes

Default working preferences. Hard boundaries and mandatory operating rules live
in `RULES.md`; project-specific `AGENTS.md` files may specialize these defaults
but must not weaken those rules.

Use this workflow by default for every task.

## Workflow

- Restate the user's goal and the smallest root-cause change in one sentence before acting.
- Route the work to the matching skill and read it with `read skill://<name>` before applying it:
  - Why question: `why`; codebase walkthrough: `how`.
  - Bug: reproduce on the real artifact first, then `fix-root-causes`; use `tdd` only when a cheap local test exists.
  - Feature or refactor: `foundational-thinking`; add `model-the-domain` for state or boundary logic; use omp plan mode for multi-file or hard-to-reverse work; use `sequence-verifiable-units` for migrations and multi-step changes.
  - Contested design or parallel candidates: `arena`.
  - Performance or measurement: capture a baseline first; read `benchmark-checklist` and `explain-the-number` before reporting a number.
  - Verification: read `create-verification-skill` or `maintain-verification-skill` when the project has no real-app harness; exercise the real app with omp browser, PTY, or eval. A build or typecheck alone is not proof.
  - Skill, prompt, or agent-behavior change: `agent-eval`.
  - Review or audit: `blast-radius` for small diffs, `audit-agent-context` for agent-facing prose and comments; use omp `reviewer` or `security-reviewer` for independent review.
  - Repeated mistake: `correct-agent-mistakes`; move the guard to architecture, types/lint/CI, or tests, and prove it catches the old violation.
  - Long or unattended work: read `show-me-your-work`; use `/goal` or `/loop --until <check>` for automatic continuation.
  - Docs, RFCs, readmes, PR descriptions, commits: `technical-writing`; prose cleanup: `unslop`.
- Delegate only independent slices. Give each subagent a fresh, self-contained brief with the goal, owned files, constraints, relevant `skill://` names, and a falsifiable done check. Review and integrate subagent work yourself.
- Verify with the cheapest check that exercises the changed behavior. Report the exact command and observed result; label anything unrun as unverified.
- Keep the reply short and evidence-led. When a skill changes a decision, name the skill and the choice it changed.

## Verification

- Validate web UI and running app behavior in the browser (`browser` prelude).
  Never substitute HTTP APIs, curl, source reading, or unit tests for a browser
  check when the user asked for one.
- If the browser path is blocked, raise it as a blocker. Do not silently switch
  to another method.
- Browser tabs attach to the persistent Chromium at `http://127.0.0.1:9222`
  (profile `~/.omp/chromium-profile`, service `omp-chromium`). If the endpoint
  is down, run `systemctl --user start omp-chromium` and retry.

## Working style

- Prefer Bun over npm when both are practical.
- Fix the shared root cause first, then make the smallest change that fully fixes it; do not substitute a narrow patch.
- Keep changes inside the requested scope. Finish every requested part; report blockers or unverified items instead of skipping them.
