# idea-to-production

**Think before you build.**

Today, writing code is the cheap part. An AI agent can build a working app in under an hour. What is still expensive, and what companies actually pay for, is knowing **what** to build, **for whom**, and **why it will work**.

This skill makes your AI agent think like a product builder first. When you tell it a new idea, it does **not** start coding. It asks the questions a strong product team would ask, one at a time, writes the answers down, and lets anyone code only after you say **"Go"**.

## Install

Copy this one line and send it to your agent (Claude Code, Codex, Gemini CLI, Cursor...):

> Install the skill from https://github.com/YoussTech-Gn/idea-to-production by following the INSTALL.md file in that repository.

That is all. The agent puts the skill in its own folder and sets itself up to start it automatically on every new idea. You open no terminal.

The repository is private for now, so you must be signed in to GitHub on your computer.

## What it looks like

You say: *"I want an app for market sellers to track who owes them money."*

Instead of generating screens, the agent asks: who exactly is this for, how do they track debts today, what already exists, and, if it launched and failed, why? At the end it gives you an honest verdict: **Go**, **Pivot** (change the idea) or **Kill** (drop it). Dropping a bad idea after one afternoon is a win. Dropping it after a month of coding is a loss.

You also get a folder of linked notes (`docs/`) that you can open in [Obsidian](https://obsidian.md) as a graph, and, after Go, a task board so several agents can work on the same project without colliding.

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

<details>
<summary>See the notes as a graph in Obsidian</summary>

Open the project's `docs/` folder as a vault, then open Graph View (Ctrl/Cmd+G). In the graph settings, under **Groups**, color `#status/done` (green), `#status/current` (yellow), `#status/pending` (gray), and one color per agent with `#owner/claude`, `#owner/codex`, `#owner/gemini`, `#owner/cursor`. Open a note's **Local graph** to see what breaks if you change your mind about it. The notes link with `[[double brackets]]`, so read them in Obsidian, not on GitHub.
</details>

<details>
<summary>Install by hand, without asking your agent</summary>

```bash
git clone https://github.com/YoussTech-Gn/idea-to-production.git ~/.claude/skills/idea-to-production
```

Use `~/.agents/skills/` for Codex CLI or `~/.gemini/skills/` for Gemini CLI. To make it start by itself, add the text of `agent-rule.md` to your agent's global instruction file (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.gemini/GEMINI.md`). To update later: `git -C <skill folder> pull`.
</details>

## Where the method comes from

Amazon's Working Backwards (Bryar and Carr), Marty Cagan's four product risks, Gary Klein's pre-mortem (HBR, 2007), Michael Nygard's Architecture Decision Records.

## License and ownership

Copyright (c) 2026 Mouhamed Youssef. Released under the [MIT License with the Commons Clause](LICENSE).

This work is mine. You can use it (including in your own business and products), change it, and share it for free. You cannot sell it or charge for it, and you must keep my name and the license notice. If you want something this does not allow, ask me first.
