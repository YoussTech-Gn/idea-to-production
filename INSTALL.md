# Install or load idea-to-production

Use these instructions when the user asks you to install the skill. You are the receiving agent. Identify your current environment and use its documented way to load a skill. Ask the user only when access, a required manual action, or a choice you cannot infer blocks progress. Keep the scope to the current project or session unless the user asks for a wider install.

## 1. Get the skill

Read the [public repository](https://github.com/YoussTech-Gn/idea-to-production) using the browser, GitHub connection, or checkout already available to your environment. Verify access before changing settings. If access is missing, ask the user to grant it through the platform's normal connection or provide an authorized copy that includes `SKILL.md` and `references/`. A link alone does not grant access. Never ask for credentials in chat or change the repository's visibility.

## 2. Use the lightest supported way to load it

| What this environment supports | What to do |
|---|---|
| A built-in skill installer or importer | Use the documented import flow at the requested scope. Keep `SKILL.md` and its `references/` together. If the user must upload or click something, show the single action they need to take. |
| A local or cloud workspace that discovers skills from files | Use the documented **project** skills directory in the active workspace. Place the skill in a folder called `idea-to-production`. Use a user-level directory only when requested and supported there. A local home folder and a cloud workspace are separate environments. |
| A session that can read links or attached files but cannot install skills | Load `SKILL.md` for the current session and make its referenced files available as needed. Tell the user this is session-only and how to load it again. |
| A session that cannot read the link or files | Explain which capability is missing and ask for the relevant files in a supported form. Report that the skill is not loaded yet. |

Prefer the platform's import mechanism when available. Use Git only where the current runtime supports it and already has authorized access. When updating a Git checkout, verify its source and use a fast-forward-only update on a clean checkout. Preserve local edits and unrelated settings. Do not commit workspace files, upload private content, broaden permissions, or enable automatic invocation outside the requested scope without approval.

## 3. Tell the user how to start

Check that the intended skill and its references can be loaded. Use the host's skill list or explicitly load it in the current session. Say whether it is installed, available only for this session, or still needs an action. Mention a reload only if the host requires it. Then show this example without running it during installation:

> Use idea-to-production. I want to make a multiple-choice quiz game.

Explain that the skill starts with the most important unanswered question and chooses how much planning the idea needs. It can suggest a small test. Building requires the user's approval.

## Optional reminder and updates

If the user wants a persistent reminder, use the host's supported project or user settings. Copy [`agent-rule.md`](agent-rule.md) only where that method is supported. On update, replace a single clearly marked managed block, preserve other rules, and check that the active settings reflect the new text. For an ambiguous or customized older rule, show the proposed change before editing.

Reference docs: [Agent Skills format](https://agentskills.io/specification), [Claude Code skills](https://code.claude.com/docs/en/skills), [Claude Code cloud access](https://code.claude.com/docs/en/claude-code-on-the-web), [Codex skills](https://developers.openai.com/codex/skills), [Gemini CLI skills](https://geminicli.com/docs/cli/skills/), [Cursor skills](https://prod.cursor.com/changelog/2-4).
