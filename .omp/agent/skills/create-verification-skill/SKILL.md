---
name: create-verification-skill
description: Use when a project has no scripted way to drive its real app and prove behavior, or runs /skill:create-verification-skill. Generates a project-local OMP verification skill and feature map for UI, CLI/TUI, desktop, or service surfaces.
disable-model-invocation: false
---

# Create Verification Skill

## Interview the repo, not the user

- Determine the primary user surface (web UI, CLI/TUI, desktop, API/service, library) and note others.
- Find the exact launch command, ready condition, ports/env/seed/auth from scripts, Makefile, or README.
- Find existing harnesses first: Playwright/Cypress/e2e, PTY/expect/tmux helpers, HTTP endpoints, OMP `browser`/CDP.
- Decide what evidence proves behavior: screenshots/video, terminal transcript, response body, logs, exit code, file/db side effects.
- Check whether two instances can run side by side.
- If the checkout cannot build or start, report the exact blocker and do not generate a skill against a broken base.

## Write `.omp/skills/verify-<app>/SKILL.md`

Frontmatter: `name: verify-<app>` and a concrete description naming the app, surface, and when to use it.

Required sections:

- **Launch:** exact start command, ready signal, empty-data-dir migrations/seed data, teardown.
- **Doctor:** one read-only check for process/build version/port ownership/auth validity.
- **Drive:** real repo selectors/commands/stable handles; use OMP `browser` for web UI, PTY/tmux for CLI/TUI, existing harnesses before new dependencies. Never drive internal setters or test-only endpoints as proof.
- **Evidence:** store proof under `.omp/verify-artifacts/<app>/`; capture action plus resulting state and side effects; mocks only where a production boundary already isolates the external system; verify what a dry-run actually skips.
- **Cleanup:** kill only processes the run started, remove scratch state, never delete evidence.
- **Helpers:** executable scripts live next to the skill and every invocation is shown in the body.
- Add `.omp/verify-artifacts/` to `.gitignore` if the repo has one.

## Seed the feature map

Create `.omp/skills/verify-<app>/features/README.md` and one file per top 3–5 user-facing features. Each feature file has these four H2 headings exactly:

- `Sub-features`
- `How to get to it (user POV)`
- `Driving it with <harness>`
- `Gotchas`

A missing precondition makes the journey fail; never weaken the journey to make it pass.

## Prove the generated skill once

- Walk its own instructions end to end: launch, doctor, drive one mapped feature, capture evidence, clean up, then confirm the evidence still exists.
- Fix failures and rerun cleanup after each failed attempt.
- If tested in a stand-in, list every extra setup step and what remains unverified.

## Maintenance

Point the user at the `maintain-verification-skill` skill for keeping the feature map honest as the app changes. Suggest a cadence only if they ask.

## Constraints

- Do not edit product code. The deliverable is the verification skill/feature map/helpers and, only if needed for verification scaffolding, a clearly marked temporary setup that cleanup removes.
- The generated skill, feature map, and helpers are project infrastructure and should be committed; only `.omp/verify-artifacts/` stays local.

## Reply

Skill path, feature count, evidence path, exact proof observed, cleanup result, unverified surfaces.

Adapted from pstack's /create-verification-skill.
