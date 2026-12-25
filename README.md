# idea-to-production

AI can help you write code quickly. The hard part is knowing what to build and why. This skill helps you organize your idea, make a plan with your agent, and run a small test to see if the idea holds up. Once you have enough evidence, you can decide what to build and start coding.

## Install

Paste this into the agent you already use:

> Install or load idea-to-production for me from https://github.com/YoussTech-Gn/idea-to-production. Follow INSTALL.md and tell me when I can use it.

Your agent checks what it can do in its current environment, on your computer or in the cloud. It installs the skill when supported or loads it for the current chat if it can read the files. The repository is public. If the agent cannot open it, use your platform's GitHub connection or download the repository and provide a local copy. [Installation guide](INSTALL.md)

## How it works

| Step | What you get |
|---|---|
| **Understand** | A specific user, current workaround, measurable outcome, and a smaller set of justified requirements. |
| **Test and decide** | A time-bounded test of the most consequential assumption, its observed result, and a recommendation. |
| **Build and release** | An approved scope, resumable task handoff, and a separate release decision with evidence from the target environment. |

The agent picks the useful checks from the [ten-point checklist](SKILL.md#select-from-the-ten-point-checklist) and explains why. You can ask for the full checklist at any time. You decide whether to build and, later, whether to launch.

Once it is loaded, try this:

> Use idea-to-production. I want to make a multiple-choice quiz game.

Other ways to start:

> Use idea-to-production to test whether this app idea is worth building.

> Use idea-to-production to resume my project from docs/blueprint.md.

For the quiz game, it might ask who will play, then suggest trying one round with a few people. If the round works, it helps you decide what to build first. If people lose interest, you can change the idea before building the rest.

For a project that moves forward, the decision record lives in `docs/blueprint.md`. Add linked evidence, decisions, and tasks where they help the team work. The Markdown notes can also be opened as an Obsidian vault. A solo developer can approve a handoff from one agent. Teams can coordinate tasks through shared Git state or a board.

The [method notes](references/method-and-sources.md) explain how company practices informed this design and where their lessons stop transferring.

## What it runs and sends

It is Markdown instructions only. It has no scripts, installs nothing and collects no data. Your agent does the work with the tools and permissions you give it.

## License and ownership

Copyright (c) 2026 Mouhamed Youssef. Released under the [MIT License with the Commons Clause](LICENSE).

You can use it (including in your own business and products), change it, and share it for free. You cannot sell it or charge for it, and you must keep the name and license notice. See the full license for terms.
