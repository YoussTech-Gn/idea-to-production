# idea-to-Production

**Think before you build.**

Today, writing code is the cheap part. An AI agent can produce a working app in under an hour. What is still expensive, and what companies actually pay for, is knowing **what** to build, **for whom**, and **why it will work**.

So a beginner who wants to become a professional should not stop at "I can code". The real step up is to think like a product builder: find a real problem, test the idea, decide the scope, and have everything organized before the first line is written.

This skill makes your AI agent do that with you. When you tell it about a new idea, it does **not** start coding. It asks the questions a strong product team would ask, one at a time, writes the answers down, and only lets anyone code after you say **"Go"**.

## A small example

You say: *"I want an app for market sellers to track who owes them money."*

Instead of generating screens, the agent asks:

- Who exactly is this for, and how do they track debts today?
- What does it cost them when someone forgets to pay?
- What already exists, and why would a seller switch?
- Imagine it launched and failed. Why?

At the end it gives you an honest verdict: **Go**, **Pivot** (change the idea) or **Kill** (drop it). Dropping a bad idea after one afternoon is a win. Dropping it after a month of coding is a loss.

You also get a folder of linked notes (`docs/`) that you can open in [Obsidian](https://obsidian.md) as a graph, and, after Go, a task board so several agents can work on the project without colliding.

## Install

This repository is private, so sign in to GitHub first (`gh auth login`, once). Then one command:

```bash
git clone https://github.com/YoussTech-Gn/idea-to-production.git ~/.claude/skills/idea-to-production
```

Restart Claude Code and type `/skills` to check it is listed.

| Agent | One project | All projects |
|---|---|---|
| Claude Code | `.claude/skills/idea-to-production` | `~/.claude/skills/idea-to-production` |
| Codex CLI | `.agents/skills/idea-to-production` | `~/.agents/skills/idea-to-production` |
| Gemini CLI | `.gemini/skills/idea-to-production` | `~/.gemini/skills/idea-to-production` |

Use the same `git clone` command with the folder from the table. To update later:

```bash
git -C ~/.claude/skills/idea-to-production pull
```

## Use it

Tell your agent: *"I have an idea for an app..."* The skill starts by itself, or you can call it by name: *"use idea-to-production"*. It asks one question at a time and tells you how far along you are.

If you would rather not call it by name every time, see the next section.

## Never forget to start it

You should not have to type a command every time. Give your agent a standing rule instead. The rule is in [`agent-rule.md`](agent-rule.md): it tells the agent to start the skill by itself whenever you bring a new idea, and to follow the task board once you have said Go.

Install it once for all your projects. The commands assume you cloned the skill into `~/.claude/skills`; if you cloned it elsewhere, change that path. Run only the lines for the agents you use, and only once each, because each command adds to the end of the file:

```bash
mkdir -p ~/.claude && cat ~/.claude/skills/idea-to-production/agent-rule.md >> ~/.claude/CLAUDE.md
```

```bash
mkdir -p ~/.codex && cat ~/.claude/skills/idea-to-production/agent-rule.md >> ~/.codex/AGENTS.md
```

```bash
mkdir -p ~/.gemini && cat ~/.claude/skills/idea-to-production/agent-rule.md >> ~/.gemini/GEMINI.md
```

For Cursor, paste the contents of `agent-rule.md` into Settings, Rules, User Rules. Tool file locations change between versions, so check your agent's docs if a rule does not seem to load. For one project only, paste it into that project's `AGENTS.md` instead.

## The steps

| # | Step | The question it answers |
|---|---|---|
| 0 | Finish line | What does "done" look like, in numbers? |
| 1 | Problem and user | Who hurts, and how much? |
| 2 | Research | What exists, and why would people switch? |
| 3 | Working backwards | If it launched, what would the announcement say? |
| 4 | Four risks | Will they want it, understand it, can we build it, can it earn money? |
| 5 | Pre-mortem | If it failed, why? |
| 6 | Scope | What is the smallest version, and what do we NOT build? |
| 7 | Design | What does the user see, before any code? |
| 8 | Technical plan | Which tools and why? What are the milestones? |
| 9 | Gate | Go, Pivot or Kill? |

## See it as a graph

Open the project's `docs/` folder as a vault in Obsidian, then open Graph View (Ctrl/Cmd+G). In the graph settings, under **Groups**, color the tags `#status/done` (green), `#status/current` (yellow), `#status/pending` (gray), and one color per agent with `#owner/claude`, `#owner/codex`, `#owner/gemini`, `#owner/cursor`. Open a note's **Local graph** to see what breaks if you change your mind about it.

The notes link to each other with `[[double brackets]]`. Obsidian draws them as threads; GitHub shows plain text, so read the notes in Obsidian.

## Several agents

After Go, agents do not talk to each other. They coordinate through files and git: one task, one owner, one branch; a different agent reviews; you are the final gate. Full rules are in `SKILL.md` under "After Go".

## Where the method comes from

Amazon's Working Backwards (Bryar and Carr), Marty Cagan's four product risks, Gary Klein's pre-mortem (HBR, 2007), Michael Nygard's Architecture Decision Records.

## License and ownership

Copyright (c) 2026 Mouhamed Youssef. Released under the [MIT License with the Commons Clause](LICENSE).

In plain words: this work is mine.

- **You can** use it, including inside your own business and your own products, change it, and share it for free.
- **You cannot** sell it, resell it, or charge people for it (or for a copy, a hosted version, or a paid course or service whose value is mostly this skill).
- **You must** keep my name and the license notice with it, and you cannot present it as your own.

If you want to do something this does not allow, ask me first.
