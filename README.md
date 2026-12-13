# idea-to-production

An Agent Skill for deciding what to build, testing the riskiest assumption, and carrying the approved work through to a verified release.

## Install

Ask your agent to install `https://github.com/YoussTech-Gn/idea-to-production` using [INSTALL.md](INSTALL.md), or follow that guide yourself. The repository is currently private. Git on your machine needs access. Installation can require a reload or a manual setting, depending on the agent.

Invoke the skill for a new product or high-impact feature. If you want a persistent reminder for every such idea, opt in through the installation guide.

## How it works

| Step | What you get |
|---|---|
| **Understand** | A specific user, current workaround, measurable outcome, and a smaller set of justified requirements. |
| **Test and decide** | A time-bounded test of the most consequential assumption, its observed result, and a recommendation. |
| **Build and release** | An approved scope, resumable task handoff, and a separate release decision with evidence from the target environment. |

The original [ten-point checklist](SKILL.md#select-from-the-ten-point-checklist) stays available. The agent suggests which checks deserve depth and explains why. For a small idea, it can group checks and defer work that cannot affect the current decision. For a costly or hard-to-reverse idea, it can use the full checklist. You can ask for a full review or extra depth on any point. Evidence, explicit approval to build, and separate authorization to launch still apply.

If you propose an app for market sellers who track debts, the agent might suggest a manual trial first. It asks what repeated behavior would justify a real build. If the result is inconclusive, it can recommend waiting, changing the idea, or explicitly approving a limited experiment. Go approves the stated build scope. Publishing or deploying requires its own authorization.

For a project that moves forward, the decision record lives in `docs/blueprint.md`. Add linked evidence, decisions, and tasks where they help the team work. The Markdown notes can also be opened as an Obsidian vault. A solo developer can approve a handoff from one agent. Teams can coordinate tasks through shared Git state or a board.

The [method notes](references/method-and-sources.md) explain how company practices informed this design and where their lessons stop transferring.

## License and ownership

Copyright (c) 2026 Mouhamed Youssef. Released under the [MIT License with the Commons Clause](LICENSE).

You can use it (including in your own business and products), change it, and share it for free. You cannot sell it or charge for it, and you must keep the name and license notice. See the full license for terms.
