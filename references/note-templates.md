# Note templates

Every note starts with frontmatter. `tags` mirror `status` so Obsidian's Graph View can color by status (and by owner for tasks). Names are unique so `[[wikilinks]]` resolve.

## Phase note (`docs/NN-name.md`)

```markdown
---
type: phase
phase: 4
status: pending        # pending | current | done
tags: [status/pending]
---
# 04 Risks

## Content
{what this phase produced}

## Exit condition
- [ ] {criterion from SKILL.md}

## Links
- Next: [[05-premortem]]
- Handled by: [[R-value]], [[R-usability]], [[R-feasibility]], [[R-viability]]

## Decided / Why / Challenge
- Decided:
- Why:
- Challenge:
```

## Risk note (`docs/risks/R-value.md`)

```markdown
---
type: risk
phase: 4
status: pending        # pending | tested | closed
tags: [status/pending, risk]
rating: High           # High | Medium | Low
---
# R-value: will people choose it over what they use now?

- Evidence: {[FACT: source] or [ASSUMPTION]}
- Cheapest test:
- Pass/fail threshold (written before the test):
- Result:

## Links (at least one failure, ADR or scope item)
- Could cause: [[F-01]]
- Handled by: [[ADR-0001-example]]
- Phase: [[04-risks]]
```

## Failure note (`docs/premortem/F-01.md`)

```markdown
---
type: failure
phase: 5
status: open           # open | prevented
tags: [status/open, failure]
---
# F-01: {specific reason it failed}

- Why it is likely:
- Prevention action:

## Links
- Comes from risk: [[R-value]]
- Prevented by: [[ADR-0001-example]] or [[T-001]] or [[06-scope]]
- Phase: [[05-premortem]]
```

## Task note (`docs/tasks/T-001.md`)

```markdown
---
type: task
phase: build
status: todo           # todo | doing | review | done | blocked
owner: codex           # claude | codex | gemini | cursor | human
tags: [status/todo, owner/codex]
depends_on: []         # e.g. [T-000]
milestone: M1
---
# T-001: {one outcome, one sentence}

## Scope
- Files this task may touch:
- Out of scope:

## Links
- Decision: [[ADR-0001-example]]
- Risk it reduces: [[R-feasibility]]
- Milestone: [[08-tech-plan]]

## How to verify
{a command or a visible result}

## Handoff (filled by the owner when done)
- Done:
- Changed files:
- Open questions:
- Reviewer (a different agent):
- Blocked reason (only if blocked):
```
