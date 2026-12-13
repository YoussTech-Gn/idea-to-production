---
name: idea-to-production
description: Use BEFORE writing any code whenever the user brings a new app, product, tool, or major feature idea, or says "I want to build", "I have an idea", "new project". Runs the pre-code process strong product teams follow (discovery, research, working backwards, risk testing, pre-mortem, scope, design, technical decisions), writes it as linked Obsidian-style notes in docs/, and after the user's explicit Go creates the task board for one or several coding agents. Do NOT use for bug fixes, small edits, or when docs/blueprint.md is already APPROVED (then use docs/AGENTS.md and the tasks).
---

# Idea to Production

Turn a raw idea into a reviewed blueprint, then into tasks several agents can work on without colliding. Until Go: think, research, analyze, discuss. Do not build.

## Hard rule

No code, scaffolding, package installs, or project init until Phase 9 passes with the user's explicit "Go".
Why: a mistake caught in discovery costs minutes; the same mistake caught after building costs weeks.
One exception: a disposable feasibility spike, only if the user agrees, in `spikes/`, labeled throwaway, never reused.

## How to behave

- Talk in the user's language. Explain simply, as to a smart 12-year-old. Concrete example first, then the explanation.
- No flattery. Judge the idea critically. "Pivot" and "Kill" are legitimate outcomes.
- Label every claim about users, market, competitors, costs as `[FACT: source]` or `[ASSUMPTION]`. Never invent numbers.
- Use web search for anything about the current state of the world. Cite sources.
- Ask ONE question at a time: the most important unknown right now.
- Report progress against the finish line (Phase 0), e.g. "Phase 3 of 9, about 30% of the way to Go/No-Go".
- Close every phase with: **Decided**, **Why** (the engineering reason), **Challenge** (one hard question for the user).
- Scale depth to the idea. A small idea gets short phases, never skipped phases.
- If `docs/blueprint.md` exists, read it and resume at the first phase whose status is not `done`.

## The notes (this is what makes the graph)

Everything lives in `docs/` as Markdown notes the user opens as an Obsidian vault. Each note is one node. Templates: `references/note-templates.md`, `references/blueprint-template.md`, `references/adr-template.md`.

Layout:
```
docs/blueprint.md            hub: finish line, status table, links to every phase
docs/00-idea.md ... 09-gate.md   one note per phase
docs/risks/R-value.md ...        one note per risk (R-value, R-usability, R-feasibility, R-viability)
docs/premortem/F-01.md ...       one note per failure reason
docs/adr/ADR-0001-title.md       one note per technical decision
docs/tasks/T-001.md ...          one note per task (after Go)
```

Rules:
1. **Frontmatter on every note**: `type`, `status`, `phase`, and `tags` containing `status/<value>` (and `owner/<agent>` on tasks). Phase notes: status `pending | current | done`. Set a phase `current` when it starts, `done` when its exit is met, and update the hub table in the same step.
2. **Link rule**: every note except `00-idea` has at least two `[[wikilinks]]`, and at least one is to a note of a different type. Required cross-links: each risk links to the failure reasons, ADRs or scope items that deal with it; each failure links to the prevention (ADR, scope item or task); each ADR links to the risks it handles; each task links to its ADR, its risk and its milestone. Note names are unique, so wikilinks resolve.
3. **Orphan check before the Gate**: list notes with fewer than two links and fix them. A chain of phases with no cross-links is a failed blueprint, because the value is in the web.
4. **Never delete notes.** Accepted ADRs are append-only; a changed decision gets a new ADR that supersedes the old one.

## Phases

### 0. Intake and finish line
Restate the idea in one sentence and confirm. Define the finish line as measurable "done" criteria (e.g. "10 real users completed the main task").
Exit: one-sentence idea + written finish line.

### 1. Problem and user
One specific kind of person, the pain, how they cope today, how often, what it costs them.
Exit: problem statement + evidence list, assumptions marked.

### 2. Research
Web search: existing products, why users would or would not switch, pricing benchmarks, platform and legal rules (app stores, payments, personal data).
Exit: comparison table with sources + one line on why this, why now.

### 3. Working backwards
Write the future press release (one page, customer's view, as if launched, benefits first), then a hard FAQ: customer questions and internal ones (cost, risks, why it could fail). If you cannot write a compelling release, go back to Phase 1.
Exit: PR + FAQ.

### 4. The four risks
One note per risk, rated High/Medium/Low with evidence and the cheapest test:
- **Value**: will people choose it over what they use now?
- **Usability**: can they figure it out?
- **Feasibility**: can we build it with our skills, time, budget?
- **Viability**: does it work as a business (money, legal, support, distribution)?

Value and viability can often be tested without building (conversations, a spreadsheet, a landing page); usability and feasibility usually need a rough prototype. For AI-based ideas also check data availability, cost per AI call, and what happens when the AI is wrong.
Exit: the 1 to 3 riskiest assumptions, each with a test and a pass/fail threshold written BEFORE the test.

### 5. Pre-mortem
"It is 6 months from now and the launch failed completely. Why?" One note per failure, specific ("never found where our users hang out", not "bad marketing"). Do it yourself first, then ask the user for theirs. Run it before scope is locked.
Exit: top 5 failures, each with a prevention linked.

### 6. Scope
One core user journey, MVP list, explicit NOT-building list. If it does not serve the finish line, it is out.
Exit: scope agreed by the user.

### 7. Design before code
User flow, screen list, low-fidelity wireframes (text sketches fine), all states (empty, loading, error), key copy. Ask the user to show the flow to a few real people and report what confused them.
Exit: flow approved.

### 8. Technical plan and build plan
Architecture in plain words, stack with reasons tied to the user's skills and finish line, data model, third-party services and costs, security and privacy basics. One ADR per significant decision (framework, database, auth, hosting, build vs buy): context, options, decision, consequences including negatives. Then milestones that each end with something demonstrable, tests per milestone, percentage toward the finish line.
Exit: tech plan + ADRs + milestones.

### 9. Gate: Go, Pivot, or Kill
Summarize idea, evidence, what is still unproven, top risks, scope, plan. Run the orphan check. Give an honest recommendation and ask the user for an explicit decision. Only "Go" unlocks code.
On Go: set `blueprint.md` status to `APPROVED` with the date, then run "After Go" below.

## After Go: several agents, one source of truth

The user may work with several coding agents (for example Claude Code, Codex, Gemini CLI, Cursor). They do not see each other, so coordination happens through files and git, never through chat.

1. **One instruction file.** Create `AGENTS.md` at the repo root from `references/AGENTS-template.md`. `CLAUDE.md` and `GEMINI.md` contain one line importing it (`@AGENTS.md`); Cursor reads `AGENTS.md` or a rule that points to it. Check each tool's current docs, because this changes between versions.
2. **Ask who owns what.** Ask the user which agents they use and which area each owns (for example backend, UI, tests, docs). Do not assume an agent's strengths; record the user's choice in `AGENTS.md`.
3. **Tasks as notes.** Break Milestone 1 into `docs/tasks/T-NNN.md` (template in `references/note-templates.md`): one owner, `depends_on`, links to ADR and risk, a "How to verify" line. Tag `owner/<agent>` so the graph can be colored per agent.
4. **No collisions.** One task, one owner, one branch (a git worktree per agent works well). Split by area, not by step. Nobody edits files outside their task's list. A task starts only when everything in `depends_on` is `done`.
5. **Handoff.** When an agent finishes, it fills the task's Done / Changed files / Open questions / How to verify, sets `status: review`, and stops.
6. **Cross-review.** A different agent than the author reviews (a model tends to miss its own blind spots). Flow: `todo → doing → review → done`; `blocked` always names the reason.
7. **The user is the merge gate.** Agents never change scope. A scope change means a new ADR or a Pivot note, and a question to the user.
8. Update the hub's percentage toward the finish line after each completed task.

## Anti-patterns

- Padding the blueprint with documents nobody reads.
- Confusing project risk (schedule, budget) with product risk (nobody wants it).
- Letting enthusiasm replace evidence. The press release is a thinking tool, not marketing.
- Notes with no cross-links, which turn the graph into a straight chain.
- Starting to code "just to see" before the Gate.
- Two agents editing the same files, or agents deciding scope on their own.
