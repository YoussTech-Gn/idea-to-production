# Install instructions (for the AI agent)

You are an AI coding agent and your user asked you to install this skill for yourself. Do these steps, then tell the user in plain words what you did. Keep your report short.

Skill repository: https://github.com/YoussTech-Gn/idea-to-production

## 1. Put the skill in your own skills folder

Use the skills folder that belongs to you (the agent you are). The folder must be named `idea-to-production`.

| If you are | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/idea-to-production` |
| Codex CLI | `~/.agents/skills/idea-to-production` |
| Gemini CLI | `~/.gemini/skills/idea-to-production` |
| Another agent | The user-level skills folder in your own documentation |

```bash
git clone https://github.com/YoussTech-Gn/idea-to-production.git <your skills folder>
```

If the folder already exists, run `git -C <your skills folder> pull` instead.

If the clone is refused because the repository is private, tell the user to sign in to GitHub on this machine (`gh auth login`) and stop. Never ask the user to paste a token into the chat.

## 2. Make yourself start it automatically

Add the text of `agent-rule.md` (it is inside the skill folder you just installed) to the end of your own global instruction file, so the user never has to call the skill by name.

| If you are | Your global instruction file |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md` |
| Codex CLI | `~/.codex/AGENTS.md` |
| Gemini CLI | `~/.gemini/GEMINI.md` |
| Cursor or another agent | Show the user the text and tell them where to paste it (Cursor: Settings, Rules, User Rules) |

Skip this step if the file already contains the heading "New ideas go through idea-to-production first". Do not change anything else in that file.

## 3. Tell the user

Say, in two or three simple sentences: where you installed the skill, which file you added the rule to, whether they need to restart you, and that from now on a new idea will start the skill by itself.

Do not run the skill during installation.
