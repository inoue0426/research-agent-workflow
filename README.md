# Research Agent Workflow

A living record of how I use AI agents for computational research: what I tried, what I stopped doing, and what I use now. The goal is to get from a research question to auditable evidence with less coordination overhead, not to run as many agents as possible.

- [Current workflow](CURRENT.md): the default setup for new work.
- [Decision log](decisions/README.md): alternatives, evidence, and what would make me revisit a decision.
- [Experiment handoff](playbooks/experiment-handoff.md): a reusable template for passing work between agents.

My current default is one accountable execution owner per research project, a separate reviewer when it adds value, and a durable experiment record outside the chat. Use the existing compute scheduler rather than building a second scheduler inside the agent layer. Start with this setup and add tooling only when it removes a specific bottleneck.

The notes describe my experience, not a controlled comparison of tools. A **Proposed** approach is not a result. This public repository contains reusable workflow notes and illustrative examples, not research datasets, unpublished results, credentials, or cluster configuration.

## How the workflow evolved

| When | Change | Why |
| --- | --- | --- |
| Before Dec 2026 | Tried central orchestration with OpenClaw. | Keep several research tracks moving and make restarts easier. |
| 2026-12-02 | [Paused OpenClaw coordination](decisions/0001-pause-openclaw.md); kept written handoffs and independent review. | Maintaining the orchestration layer was taking time away from testing research questions. |
| 2026-12-24 | [Documented the current default](CURRENT.md): one execution owner per project and a separate reviewer. | Keep job ownership clear without a second orchestration layer. |
| 2026-12-24 | [Proposed a one-review Orca trial](decisions/0002-orca-trial.md); not adopted yet. | Test whether it makes handoffs easier without moving active work. |

Add a row when the workflow changes or a trial lands: **date · what changed · why**. Link to a decision note for details. Keep old rows and update `CURRENT.md` only when the default changes.
