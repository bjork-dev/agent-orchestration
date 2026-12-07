# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate a team of custom agents that will build Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Breaks the request into phases, delegates to specialists with explicit file scopes, runs work in parallel only when scopes don't overlap, verifies the integrated result. Does not implement. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repo and docs, then returns an implementation plan with steps, file assignments, dependencies, edge cases, and validation. Writes no code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements code and logic within its assigned files, plus runnable-app support such as `.vscode/launch.json` (`cwd` set to `${workspaceFolder}/app`, opening `index.html`). Validates before reporting. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Handles UI/UX, accessibility, and styling: a polished, responsive dashboard with project cards, status badges, and priority treatment (`.dashboard`, `.project-card`). | `.github/agents/designer.agent.md` |

## Workflow

1. The Orchestrator asks the Planner for a plan.
2. It splits the plan into phases with file assignments.
3. Coder and Designer work in parallel only on non-overlapping files.
4. The Orchestrator verifies the combined result and reports back.

All agents are told not to stage, commit, or push. I control git through Copilot CLI prompts.
