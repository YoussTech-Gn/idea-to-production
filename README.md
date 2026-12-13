# idea-to-blueprint

**Think before you build.**

You have an idea for an app. You are excited, so you open your AI coding agent and say "build it". Two weeks later you have a lot of code, and you find out nobody wanted it, or it was far harder than you thought.

This skill stops that. When you tell your agent about a new idea, it does not start coding. It first walks you through the questions a strong product team would ask, one at a time, and writes the answers down. Only when you say **"Go"** does it let anyone write code.

## A small example

You say: *"I want to build an app for market sellers to track who owes them money."*

Instead of generating screens, the agent asks things like:

- Who exactly is this for, and how do they track debts today? (a notebook? memory?)
- What does it cost them when someone forgets to pay?
- Are there apps that already do this? Why would a seller switch?
- Imagine it launched and failed. Why did it fail?

At the end it tells you honestly: **Go**, **Pivot** (change the idea), or **Kill** (drop it). Killing a bad idea after one afternoon of questions is a win, not a failure. It is far cheaper than killing it after a month of coding.

## What you get at the end

A folder of linked notes, `docs/`, that you can open in [Obsidian](https://obsidian.md) and see as a graph, a map where every risk, decision and task is connected to the things it affects.

If you say Go, the agent also builds a task board and one shared instruction file (`AGENTS.md`), so you can use several agents (Claude Code, Codex, Gemini CLI, Cursor) on the same project without them stepping on each other.

## Install

This is a private repository, so you need to be signed in to GitHub (`gh auth login` once, or use your normal git login).

**Claude Code, for all your projects:**

```bash
git clone https://github.com/YoussTech-Gn/idea-to-blueprint.git ~/.claude/skills/idea-to-blueprint
```

Restart Claude Code, then type `/skills` to check that `idea-to-blueprint` is in the list.

**Only for one project:** run the same command from the project folder, but clone into `.claude/skills/idea-to-blueprint` instead.

**Other agents:** clone into the folder your agent reads skills from.

| Agent | One project | All projects |
|---|---|---|
| Claude Code | `.claude/skills/idea-to-blueprint` | `~/.claude/skills/idea-to-blueprint` |
| Codex CLI | `.agents/skills/idea-to-blueprint` | `~/.agents/skills/idea-to-blueprint` |
| Gemini CLI | `.gemini/skills/idea-to-blueprint` or `.agents/skills/idea-to-blueprint` | `~/.gemini/skills/idea-to-blueprint` |

To get future improvements later:

```bash
git -C ~/.claude/skills/idea-to-blueprint pull
```

## How to use it

Just talk to your agent about a new idea: *"I have an idea for an app..."* or *"I want to build..."*. The skill wakes up by itself. You can also ask for it by name: *"use idea-to-blueprint"*.

The agent asks **one question at a time**, tells you how far along you are (for example "Phase 3 of 9"), and ends every phase with three short lines: what was decided, why, and one hard question for you to think about.

If you want it to be impossible to forget, add this line to your project's `AGENTS.md`:

> Before writing code for any new app, product, or major feature, run the `idea-to-blueprint` skill and do not code until `docs/blueprint.md` is marked APPROVED.

## The 10 steps, in plain words

| # | Step | The question it answers |
|---|---|---|
| 0 | Finish line | What does "done" look like, in numbers? |
| 1 | Problem and user | Who hurts, and how much? |
| 2 | Research | What already exists, and why would people switch? |
| 3 | Working backwards | If it launched, what would the announcement say? |
| 4 | The four risks | Will people want it, understand it, can we build it, can it make money? |
| 5 | Pre-mortem | If it failed, why? |
| 6 | Scope | What is the smallest version, and what are we NOT building? |
| 7 | Design | What does the user see and do, before any code? |
| 8 | Technical plan | Which tools, and why? What are the milestones? |
| 9 | Gate | Go, Pivot, or Kill? |

## Seeing your notes as a graph

1. Install Obsidian and choose "Open folder as vault". Pick the project's `docs/` folder.
2. Open Graph View (the graph icon in the left bar, or Ctrl/Cmd+G).
3. Color the dots so you can read the project at a glance. In the graph settings, open **Groups** and add:

| Query | Meaning | Suggested color |
|---|---|---|
| `tag:#status/done` | finished | green |
| `tag:#status/current` | in progress now | yellow |
| `tag:#status/pending` | not started | gray |
| `tag:#owner/claude` | task owned by Claude | your choice |
| `tag:#owner/codex` | task owned by Codex | your choice |
| `tag:#owner/gemini` | task owned by Gemini | your choice |
| `tag:#owner/cursor` | task owned by Cursor | your choice |

4. Open a note, for example a technical decision, and use the **Local graph**. It shows which risks that decision handles and which tasks depend on it. Use it to answer "what breaks if I change my mind here?"

The notes link to each other with `[[double brackets]]`. Obsidian draws these as threads. GitHub shows them as plain text, so read the notes in Obsidian, not on GitHub.

## Working with several agents

After you say Go, the agents never talk to each other. They coordinate through files and git:

- One task has one owner and one branch.
- Agents split work by area (backend, UI, tests), not by step.
- When an agent finishes, it writes a short handoff in the task note and stops.
- A different agent reviews the work, because a model misses its own blind spots.
- You are the final gate. No agent changes the scope without asking you.

The full rules are in `SKILL.md`, under "After Go".

## What is in this repository

```
SKILL.md           the instructions the agent follows (the actual skill)
references/        templates the agent fills in: blueprint, notes, decisions, AGENTS.md
README.md          this file
```

## Where the method comes from

- Amazon's "Working Backwards" (the press release and FAQ), by Bryar and Carr
- Marty Cagan's four product risks (SVPG)
- Gary Klein's pre-mortem (Harvard Business Review, 2007)
- Michael Nygard's Architecture Decision Records
