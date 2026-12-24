# Current workflow

Last reviewed: 2026-12-24. This is a default, not a claim that the same tool is best for every project.

| Role | Default | Boundary |
| --- | --- | --- |
| Execution owner | One Claude Code or Codex session per project | Owns experiment state and is the only agent that submits or resumes jobs for that project. Inherit the existing owner when work is already running. |
| Independent reviewer | Codex for Claude-led work, or an explicitly separate reviewer | Reviews an exact commit, configs, outputs, and analysis assumptions. Read-only by default; if unavailable, mark the review pending. |
| Research discussion and writing | ChatGPT | Discuss hypotheses, interpret results, or revise prose; do not treat chat history as the record of what ran. |
| Coordination and optional research | Dot for reminders and follow-ups; Muse for bounded parallel tasks when useful | No duplicate compute ownership. |
| Compute | The project's existing scheduler or launch scripts | Job state comes from the scheduler and verified outputs, not from an agent's recap. |

## Default loop

1. **Scope:** Write the scientific question, primary comparator, endpoint, controls, and what would change the conclusion before reading the outcome.
2. **Record:** Give the run a stable ID. Save the code revision, config, seed, output location, owner, and scheduler job ID in the project record. Keep restricted material on approved infrastructure.
3. **Execute:** Check the record and scheduler before launching. Resume existing work rather than duplicating it. A completed training job is not a completed evaluation.
4. **Verify:** Check that expected outputs exist and match the intended config, cohort, and splits. Separate completed results, inconclusive results, and experiments that never actually tested their question.
5. **Review:** Ask an independent agent to inspect the same evidence. Leave disagreements and caveats visible. Do not change the primary endpoint or comparison after looking at the result.
6. **Integrate:** One task per branch or worktree; the maintainer reviews and merges. Stop when the next run would not distinguish between plausible explanations.

## Manuscripts that also use Overleaf

When Overleaf and agents can both edit the same files, sync pending Overleaf edits first. Branch from the refreshed default branch, review and merge the agent changes, then pull them into Overleaf and compile the exact PDF that will circulate. A tool-name prefix can help attribution, but it does not prevent conflicts.
