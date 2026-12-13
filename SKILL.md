---
name: idea-to-production
description: Guide a new app, product, tool, or high-impact feature from discovery to an evidence-based build decision and a verified release. Use before implementation for substantial new ideas, or to resume a project already using its blueprint. Skip routine fixes, small edits, and standalone questions.
---

# Idea to Production

Work in the user's language. Ask the most consequential unanswered question first. Explain material choices in terms of the evidence, downside, and cheapest way to learn. Base progress on recorded outcomes and show the next decision.

## Permissions and record

- Product code, scaffolding, dependency installation, and project init require explicit user approval for a build that qualifies under Test and decide. A narrowly scoped feasibility spike before that approval still requires separate user consent. Keep it disposable in `spikes/` or a separate sandbox, with a time limit and a question to answer. Keep it out of the product and release.
- Compare the requested scope with the approved scope on every resume. Renew approval for material changes to the target user, core outcome, scope, cost, or risk commitments. Routine fixes and small edits follow the project's normal workflow.
- For an active planning or delivery engagement, use `docs/blueprint.md` as the durable record ([template](references/blueprint-template.md)). Keep status in its frontmatter. Add linked Markdown notes only where they improve decisions or handoff. See [note templates](references/note-templates.md) when adding evidence, tasks, or a release record. A standalone assessment can stay in chat.
- Before resuming, read the blueprint and inspect the recorded decision, scope, evidence, and actual artifacts. A legacy `DRAFT` continues from the unanswered decision. A legacy `APPROVED` label alone supplies neither approval evidence nor a completed handoff. Honor a recorded explicit Go when its approved scope is clear. Ask if the approval or scope is ambiguous. Preserve old notes and migrate only the active record when work resumes.
- For a new high-impact feature in a project with an existing blueprint, open a new discovery cycle for that scope. Keep the earlier build and release decisions in a dated history section or linked record. Update the blueprint's current scope and status once the new cycle starts. An earlier feature's Go never applies to a new scope, even if the product is already live.

## Select from the ten-point checklist

The three sections below organize the work. Keep these ten original checks available for every idea, and choose the depth and artifacts for the project. Start with the highest-value check using what the user has already told you. Choose a sensible default without asking them to select a planning path first. Explain briefly why a check matters when it affects their next decision. The user can ask for a full review or more depth on any check. A simple idea can combine related checks in one conversation or note. Defer a check when it cannot change the current decision, and say when it matters again if the risk is material. Revisit the selection when the scope or evidence changes.

| Check | Use it to decide |
|---|---|
| 0. Intake and finish line | What does success look like, and how will we know? |
| 1. Problem and user | Who has the problem, and what do they do today? |
| 2. Research | Which alternatives, constraints, and current facts could change the choice? |
| 3. Working Backwards | Would a short customer-facing promise or PRFAQ clarify what users gain? |
| 4. Four risks | Which of value, usability, feasibility, and business viability needs evidence now? |
| 5. Pre-mortem | Which plausible failure would materially change scope, safeguards, or timing? |
| 6. Scope | What must the first version deliver, and what can wait? |
| 7. Design | Which user flows or states need a sketch, prototype, or user test? |
| 8. Technical and build plan | Which technical choices, dependencies, and milestones need agreement before building? |
| 9. Go, Pivot, or Kill | Do the evidence and scope support an explicit build decision? |

Always capture the user, problem, success criterion, pivotal risk evidence when applicable, first scope, and explicit build decision. The handoff and release requirements below still apply. A simple offline multiple-choice game might need a brief user and outcome statement, a test with a handful of questions, and a small build scope. For a multiplayer version with accounts or prizes, deepen alternative research, design, feasibility, and the pre-mortem where they can change the decision.

## 1. Understand

- State the user, their current workaround, the problem and its cost or frequency, and a measurable outcome. Separate observed evidence from assumptions. Link dated sources for current external claims and label limitations. A competitor page can confirm an offering. Adoption and willingness to switch need their own evidence.
- Compare plausible approaches to the same outcome. Include the current workaround and a simpler or manual option where relevant. For each major requirement, ask what outcome or constraint justifies it. Remove anything without a reason to be in the first scope. Preserve applicable privacy, safety, and regulatory requirements.
- Scale the work to reversibility, cost, and uncertainty. Keep a short brief for cheap, reversible decisions. Add a short customer-facing PRFAQ, a pre-mortem, or deeper alternatives research when it can change the decision. For background on these choices, see [method and sources](references/method-and-sources.md).

## 2. Test and decide

- Rank value, usability, feasibility, and business viability. Start with the uncertainty most likely to invalidate the idea or force expensive rework. Choose the cheapest discriminating test, such as observing the current workflow, a manual trial, a low-fidelity prototype, or a consented feasibility spike.
- Before the test, record the assumption, method, metric, threshold, time or cost limit, and what to do if the result is weak. Then record what actually happened, with source, conditions, and limitations. Distinguish met, missed, inconclusive, and unrun. Treat small-sample signals within the limits of the test. A plan, a polished prototype, or a research summary supplies no test result by itself.
- Recommend `Go`, `Pivot`, or `Kill` once the evidence supports it. If pivotal evidence is unrun, inconclusive, or below threshold, keep the decision on hold or suggest a pivot/stop. If the user chooses to accept an essential uncertainty, seek explicit approval for a bounded experiment with approved scope, budget, stop condition, and review date before writing experiment code. If a threshold was missed, require a revised hypothesis and test before recommending full build.
- Full-build approval unlocks product work when the recorded evidence meets the criteria for the pivotal assumptions in that scope. For low-risk work without a pivotal assumption, record why. An instruction to proceed despite missing or adverse pivotal evidence can authorize only a separately agreed bounded experiment. For ordinary residual risks, record what the user accepts and how to detect or reverse a bad outcome.
- For a build decision, agree the smallest working journey, out-of-scope items, acceptance checks, and any material architectural trade-offs. Use an [ADR](references/adr-template.md) only for consequential choices. Record the user's explicit decision, date, approved scope, evidence, and accepted residual risks. Record a pivot's new hypothesis and revisit the relevant tests. Record a kill and stop.

## 3. Build and release

### Prepare or resume the handoff

- Go authorizes preparation and execution of its approved build scope. A bounded experiment authorizes only its recorded scope. Keep the workflow `handoff_pending` until root `AGENTS.md` is linked to the blueprint, the current milestone has actionable task notes, and owners and acceptance checks are present. Preserve existing project instructions and append or integrate only the missing guidance from the [AGENTS template](references/AGENTS-template.md). Add tool-specific imports only when needed and supported by that tool.
- On interruption, re-read the approval and reconcile actual artifacts before coding. Create only missing items, preserve existing identifiers and completed work, and verify the checklist before advancing to `building`. Never infer completed setup from a status label. For legacy projects, retain relevant evidence and check unresolved pivotal assumptions before resuming product work. A return from a bounded experiment requires a new full-scope Go to continue into product delivery.
- Give each task one owner, explicit files or boundaries, dependencies, and a verification method. In multi-agent work assign parallel tasks only when they can proceed independently and have clear ownership. Use separate branches or worktrees where useful. Record status in the shared integration branch or agreed board, and start a dependent task only once the prerequisite is accepted there and its changes are available on that task's base.
- Review against acceptance checks before marking a task `done`. Use a different reviewer when available. With one coding agent, the user can accept the change after seeing the verification evidence. If required review is unavailable, keep the task in `review` and say who is needed. At each milestone, demonstrate its outcome and plan the next approved milestone as needed.

### Decide release readiness separately

- For a release candidate, record the target, candidate version, scope, acceptance results, a smoke check, how to detect regressions, rollback or recovery steps, and the responsible person. Add staged rollout, migrations, restore drills, or operational checks when the changes warrant them. Recheck the actual candidate if it changes.
- Mark `release_ready` only after verifying the readiness checks for that exact candidate and target. Deploy or publish only when both readiness and explicit authorization are recorded for that candidate and target. A request such as “push it live” can authorize an already identified candidate and target. Clarify either one if ambiguous. A prior Go to build or to run a bounded experiment does not authorize a production release.
- Mark `released` only after the release is observed in the intended environment and the post-release check passes. Record the deployed version and outcome. If verification fails, record `release_failed`, disclose the result, and use the agreed recovery path within authorized permissions. Recheck readiness before retrying. Review the original outcome metric after launch before expanding the scope.
