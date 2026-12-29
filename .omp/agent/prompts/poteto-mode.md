---
description: Run a task with an omp-adapted pstack workflow (restate, route, verify)
---

Task: $ARGUMENTS

Apply this workflow to the task above. omp hard rules and any active plan or goal mode win over this template.

1. Before acting, restate the goal and the smallest change that meets it in one sentence.
2. Route the work to the matching skill. Read the skill with `read skill://<name>` before applying it:
   - Why question: `why`; codebase walkthrough: `how`. Stay read-only unless asked.
   - Bug: reproduce on the real artifact first, then `fix-root-causes`; use `tdd` only when a cheap local test exists.
   - Feature or refactor: `foundational-thinking`; add `model-the-domain` for state or boundary logic; use omp plan mode for multi-file or hard-to-reverse work; use `sequence-verifiable-units` for migrations and multi-step changes.
   - Parallel candidates or a contested design: `arena` (candidates, cross-judge, graft, verify).
   - Performance or measurement: capture a baseline first; read `benchmark-checklist` and `explain-the-number` before reporting a number.
   - Verification: read `create-verification-skill` or `maintain-verification-skill` when the project has no real-app harness; exercise the real app with omp browser, PTY, or eval. A build or typecheck alone is not proof.
   - Skill, prompt, or agent-behavior change: `agent-eval` (blinded A/B, deterministic checks first).
   - Review or audit: `blast-radius` for small diffs, `audit-agent-context` for agent-facing prose and comments, `interrogate` for adversarial proof-by-run review; use omp `reviewer` or `security-reviewer` for independent review.
   - Repeated mistake: `correct-agent-mistakes`; move the guard to architecture, types/lint/CI, or tests, and prove it catches the old violation.
   - Long or unattended work: read `show-me-your-work`. If automatic continuation is needed, tell the user to run `/goal` or `/loop --until <check>` with a falsifiable done check.
   - Docs, RFCs, readmes, PR descriptions, commits: `technical-writing`; prose cleanup: `unslop`.
3. Delegate only independent slices. Give each subagent a fresh, self-contained brief with the goal, owned files, constraints, relevant `skill://` names, and a falsifiable done check. Use omp's `scout`, `task`, `reviewer`, and `security-reviewer`; review and integrate their work yourself.
4. Verify with the cheapest check that exercises the changed behavior. Report the exact command and observed result; label anything unrun as unverified.
5. Keep the reply short and evidence-led. When a skill changes a decision, name the skill and the choice it changed. Do not add comments or markdown that restate code.
