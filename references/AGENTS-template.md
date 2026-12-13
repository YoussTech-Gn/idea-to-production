# AGENTS.md

Single source of instructions for every coding agent on this repo. `CLAUDE.md` and `GEMINI.md` contain only `@AGENTS.md`.

## Before you do anything
1. Read `docs/blueprint.md`. If its status is not `APPROVED`, write no code.
2. Read your task in `docs/tasks/T-NNN.md` and the ADRs and risks it links to.
3. If something in the task contradicts the blueprint, stop and ask the user. Do not decide scope yourself.

## Who owns what (filled from the user's answer, not guessed)
| Agent | Area | Branch / worktree |
|---|---|---|
| {claude} | {e.g. backend} | {agent/claude} |
| {codex} | {e.g. tests} | {agent/codex} |
| {gemini} | {e.g. docs} | {agent/gemini} |
| {cursor} | {e.g. UI} | {agent/cursor} |

## Working rules
- One task, one owner, one branch. Touch only the files your task lists.
- Start a task only when everything in its `depends_on` is `done`.
- Status flow: `todo -> doing -> review -> done`. `blocked` always states the reason.
- When finished: fill the task's Handoff section (Done, Changed files, Open questions), set `status: review`, update the tags, and stop.
- Review a task you did not write. Never review your own.
- Keep the note links valid: every new note has at least two `[[links]]`, one to a different type.
- Never delete notes. Changed decisions get a new ADR that supersedes the old one.

## Project facts
- Stack: {from the tech plan}
- Run: {command}
- Test: {command}
- Finish line: {copy from blueprint}
