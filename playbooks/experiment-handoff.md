# Experiment handoff

Copy this into the project's approved workspace. The entries below are illustrative.

| Field | What to record |
| --- | --- |
| Question | The specific uncertainty this run can resolve |
| Run ID and owner | Stable ID and the single agent or person authorized to submit/resume it |
| Inputs | Immutable code revision, config, seeds, dataset version, and split IDs |
| Evaluation | Endpoint, controls, aggregation unit, and decision rule fixed before reading outcomes |
| Execution | Scheduler/job ID, status, expected outputs, and verification method |
| Evidence | Aggregate metrics, uncertainty, failed checks, and output references |
| Next decision | One action, who owns it, and what result would justify it |

Keep three distinct states: **training finished**, **evaluation verified**, and **interpretation reviewed**. If a run failed to manipulate the intended quantity, say it did not test that hypothesis. If an automated check reports no outputs, verify the path and a known-good run before retrying.

For independent review, pass the exact revision and the minimum approved artifacts. Keep dataset rows, raw predictions, secrets, private paths, and infrastructure identifiers out of public notes. Share public aggregate results only when cleared for release.
