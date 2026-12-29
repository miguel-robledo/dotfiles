---
name: how
description: Use when the user asks how X works, wants a code walkthrough before changing something, or asks where code should live, which package owns it, or which layer it belongs in. Explains subsystem architecture and runtime flow. Use why for motivation.
---

# How

Explore the codebase to answer "how does X work?" questions.

If the scope is ambiguous, state your interpretation and explore. The user can redirect.

## 1. Explore

Spawn one read-only omp `scout` subagent to explore and explain in one pass. If it lacks a tool the question needs, use a `task` subagent with the same brief and tell it not to edit files. Give the subagent the user's question and this brief:

> You are writing an architectural explanation for a senior engineer. Explore the codebase and write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model. They should understand the architecture well enough to start working in it confidently. You have read-only access to the codebase.

## 2. Present

Present the subagent's output. Light edits for clarity or context from the conversation are fine. Do not substantially rewrite it.

Adapted from pstack's /how.
