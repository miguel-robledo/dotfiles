---
name: why
description: Use when the user asks why code works this way, why a choice was made, or wants decision rationale, regressions, postmortems, or data-backed thresholds.
disable-model-invocation: false
---

Answer from the record, not the code: read the commits and PR discussions that introduced the target and each later change, and other sources if the trail is thin. Cite what the authors wrote, mark your own inferences as inferences, and say what the record does not answer.

When the trail is thin or there are no PR discussions, say so and fall back to commit history and code, clearly labeling what is inferred.

Adapted from pstack's /why.
