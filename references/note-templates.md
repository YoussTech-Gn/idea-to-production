# Supporting notes

Add a standalone note when another decision or person needs to refer to it. Use unique names. When handing off, check that required links actually resolve to the intended notes or files. A short project can keep the same information in its blueprint.

## Experiment or evidence note (`docs/evidence/E-001.md`)

```markdown
---
type: evidence
status: planned
---
# E-001 — Question under test

- Risk and falsifiable assumption
- Method, participants or conditions, and source
- Metric, threshold, and limit set before testing
- Decision for met, missed, or inconclusive results
- Observed result, date, limitations, and link to source
- Effect on the decision
- Related: [[blueprint]]
```

Update status to `met`, `missed`, `inconclusive`, or `unrun` when recording the outcome. Use links to an actual ADR or failure note where useful.

## Task (`docs/tasks/T-001.md`)

```markdown
---
type: task
status: todo
owner: unassigned
depends_on: []
---
# T-001 — One verifiable outcome

- Milestone and purpose: [[blueprint]]
- Allowed files or boundary, and out of scope
- Acceptance checks and how to verify
- Evidence, decisions, or risks relevant to this task
- Handoff: changes, evidence, and open questions
- Reviewer and acceptance outcome
```

Use `todo`, `doing`, `review`, `done`, or `blocked`. Name the blocker when blocked. Replace `unassigned` before the task is ready. Dependency IDs refer to tasks that exist. Use the project's shared integration branch or board for accepted status.

## Release record (`docs/releases/<version>.md` or in the blueprint)

- Candidate version, target environment, and intended rollout
- Acceptance evidence and smoke check
- Monitoring signal, response criteria, and responsible person
- Rollback or recovery plan and verification when warranted
- Release authorization, date, candidate, and target
- Observed deployed version, post-release result, and follow-up metric
