# Install idea-to-production

1. Confirm the intended agent, preferred scope (one project or all projects), and that it supports file-based Agent Skills. Use a trusted Git checkout of this private repository. For HTTPS, Git needs credentials with read access. Signing in to the GitHub website alone does not configure terminal Git. Use the normal credential flow for your host and never paste credentials into chat. See [GitHub's CLI authentication guide](https://docs.github.com/en/github-cli/github-cli/authenticating-with-github-cli).
2. Clone into the selected skills directory with the folder name `idea-to-production`. Examples below use user scope. Use the agent's documented project scope if this is for one project. Quote the destination and use your shell's syntax for home directory paths.

   | Agent | User-scope location |
   |---|---|
   | Claude Code | `~/.claude/skills/idea-to-production` |
   | Codex CLI | `~/.agents/skills/idea-to-production` |
   | Gemini CLI | `~/.gemini/skills/idea-to-production` |
   | Cursor or another compatible tool | Verify the current skill discovery path in that tool's settings or documentation. |

   ```sh
   git clone https://github.com/YoussTech-Gn/idea-to-production.git <skill-directory>
   ```

   Replace `<skill-directory>` with the actual destination. If it exists, first verify that it is the expected checkout. Check for local edits and stop if updating would overwrite them. For a clean expected checkout, update with `git -C <skill-directory> pull --ff-only`.
3. Reload or restart as required by the tool and inspect its skill list or context. Confirm the skill is loaded from the intended location, particularly if multiple copies have the same name. Try invoking it explicitly on a sample idea in a disposable project without granting build or release permissions. Report the skill path and what you verified. If the tool or its settings require a manual step, identify that step.

## Optional always-on reminder

Skill installation and a persistent reminder are separate. Add or update the reminder only if the user wants it, at the narrowest scope they select. For user-wide CLI settings, the usual files are `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, and `~/.gemini/GEMINI.md`. For Cursor or another tool with UI-managed rules, show the text and guide the user to the appropriate user or workspace rule setting unless the tool provides a supported way to edit it directly.

- Copy the managed block from [`agent-rule.md`](agent-rule.md). Replace exactly one existing block delimited by the matching markers on update. Preserve all other instructions. If markers are missing, malformed, or duplicated, inspect before editing.
- If upgrading a pre-marker install with the old heading, check whether it contains a customized rule. Replace the exact old block only when identifiable and the user requested the rule update. Present a diff when ownership is ambiguous. Avoid adding two rules with the same purpose.
- Verify the active rule after reloading. Report whether it is active and how to remove it. To uninstall, remove the managed block only and uninstall or move the skill checkout through the agent's normal workflow.

Location and context references: [Claude Code](https://code.claude.com/docs/en/skills), [Codex](https://developers.openai.com/codex/skills), [Gemini CLI](https://geminicli.com/docs/cli/skills/), [Cursor](https://prod.cursor.com/changelog/2-4).
