# Idea-to-production project workflow

Integrate this section into the root `AGENTS.md` and preserve all existing instructions. Tool-specific context files can import or point to it when the installed tools support that behavior. Preserve any other content already in those files.

- Read [the project blueprint](docs/blueprint.md) and your assigned task. Verify the explicit approval and current scope before product changes. If the decision or handoff is missing, load `idea-to-production` and resume at the missing step.
- Stay within the task's approved boundary. Wait until dependencies are accepted on the shared integration branch or board and present on your task's base.
- Record verification evidence and hand off in `review`. A different agent can review when available. With a single coding agent, the user can accept the change from the recorded evidence. Keep the task in `review` if required review is unavailable. Record `done` on the shared branch or board only after acceptance.
- Surface scope changes for approval and record the reason. Use a new ADR to supersede an accepted decision when needed.
- Release requires authorization for the candidate and target environment, with observed post-release verification.
