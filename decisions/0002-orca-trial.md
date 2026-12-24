# 0002 — Trial Orca on one review before adopting it

**Decision date:** 2026-12-24  
**Status:** Proposed; not evaluated in this workflow

## Why consider it

[Orca](https://orca.dev/docs) offers a shared interface for multiple coding agents and separates work with Git worktrees. That might reduce terminal switching and make independent review handoffs easier. It does not remove the need for a compute owner or a record of what actually ran.

## Smallest useful trial

Use Orca for one independent review on a disposable worktree. Give the reviewer the exact commit, question, and approved artifacts. Do not migrate existing running sessions, submit jobs from the review workspace, or allow it to push directly to the default branch.

## Adoption rule

Keep it if the handoff takes fewer manual steps and the reviewer can reproduce the important checks without confusing branches or duplicating jobs. Otherwise keep the current CLI and branch workflow. Do not infer success from the number of agents launched.
