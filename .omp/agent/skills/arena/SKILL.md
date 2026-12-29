---
name: arena
description: Use when the user wants parallel candidates at the same task, picks a base, and grafts the strongest parts of the losers into it, or runs /skill:arena. Use when one attempt at a non-trivial artifact would lock in the wrong shape.
---

# Arena

Open an omp todo list with one entry per phase (Frame, Fan out, Cross-judge, Pick, Graft, Verify) before launching anything.

## Phase A: Frame

Every candidate gets the same prompt, so the prompt is the contract.

1. State the artifact each candidate is producing.
2. Derive the rubric: 3-6 concrete gradeable criteria for what success looks like on *this* task. It is the picker's tool in Phase D. Candidates only see the task.
3. Pick 2-4 runners, one per candidate. Use different configured model families when omp exposes a way to choose per subagent; otherwise run all candidates on the session model and say so. For multiple design directions, add more runners; repeat one model when the work is generation-bound, not judgment-sensitive. Pick each subagent's reasoning effort for the job.
4. Give each candidate its own output location: a git worktree where possible, otherwise `/tmp/arena-<slug>/candidate-<n>/` (per `separate-before-serializing-shared-state`).
5. Give each candidate the task, the path to the shared grounding, its own output path, and instructions to produce the artifact and a short rationale naming the alternatives it considered and what it rejected.

## Phase B: Fan out

Spawn all N candidates in one `task` batch, one subagent per candidate, in parallel. If a candidate produces no output, proceed with N-1 and note the dropout.

## Phase C: Cross-judge

After all candidates complete, spawn one read-only judge (`scout`, or `reviewer` when it needs to run checks) from a different model family than the parent when one is available. The judge scores each candidate, by output path label, on each rubric criterion and recommends a base. If no different family is available, skip the judge and say the vendor check did not run.

## Phase D: Pick a base

Read every candidate end to end before picking. Score each against the rubric criterion by criterion, not on holistic feel, and compare with the cross-judge when Phase C ran one. Agreement on the base confirms the pick. Disagreement means one of you is biased or the rubric was ambiguous. Read both rationales before deciding.

Pick the base a future maintainer can extend most easily without breaking invariants. When two feel tied, prefer the cleaner boundary or smaller API.

## Phase E: Graft

Walk each losing candidate once more for what is worth porting into the base, usually one or two things per candidate, not most of it. Fold each graft in by hand so the result stays coherent under one mental model (`foundational-thinking`). Do not paste mechanically.

If the candidates converge on one shape, that is strong agreement. Note it and ship the consensus shape. No graft is needed. If they wildly diverge, Phase A was under-specified. Reframe and re-run rather than averaging the divergence.

## Phase F: Verify

Verify the synthesized artifact against the real artifact per the repository rules. If verification finds a problem the arena missed, either Phase A was wrong (reframe and re-run) or a candidate caught it and you missed the graft (go back to Phase E). Do not paper over it.

## Outputs

One synthesized artifact, with a short synthesis note alongside naming the base and why, the cross-judge's verdict or that Phase C skipped the judge, each graft with its source candidate, what was rejected and why, any convergence or dropouts, and the verification result.

Adapted from pstack's /arena.
