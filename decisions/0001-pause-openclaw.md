# 0001 — Pause central OpenClaw orchestration

**Decision date:** 2026-12-02  
**Status:** Paused in this workflow

## What I tried

I ran a centralized [OpenClaw](https://github.com/openclaw/openclaw) setup to coordinate multiple research tracks. A coordinator dispatched workers, scheduled checks followed progress, and a separate review layer checked work before accepting results. The motivation was to keep long-running research moving when I was away and make it possible to resume without reconstructing everything from chat.

## What happened

The setup helped make handoffs and status reporting explicit. But maintaining the coordinator, scheduler layer, review gates, and audit trail started competing with the work those layers were meant to support. More jobs and status reports did not reliably produce more experiments that resolved a scientific question. Incident recovery and runtime constraints also added work for the person overseeing the system.

That is a retrospective on this deployment, not evidence that OpenClaw performs poorly in general.

## Decision

Pause the centralized orchestration layer. Preserve existing research artifacts, negative results, and running compute jobs. Give each project one accountable Claude Code or Codex session; use the existing compute scheduler for execution and a separate reviewer for consequential results. Keep the written decisions and reproducible handoffs.

## What I stopped doing

- Treating one coordinator as the mandatory entry point for every project.
- Polling frequently just to generate status updates.
- Adding infrastructure before identifying a recurring workflow problem it would solve.

## When to revisit

Pilot a narrower setup only if manual handoffs become a repeatable bottleneck. Compare human intervention time, duplicate runs, and reproducible completions against the simpler workflow. Keep the pilot small enough to stop without affecting active jobs.
