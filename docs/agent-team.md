# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the work of building Mona's Project Pulse dashboard. The custom agents below are defined in `.github/agents/`.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 | Breaks down the request, delegates to Planner, Coder, and Designer with explicit file scopes, runs work in parallel only when scopes don't overlap, and verifies the integrated result. Does not implement. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 | Researches the repo and docs, then returns an ordered plan with file assignments, dependencies, parallel/sequential work, edge cases, and validation expectations. Writes no code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 | Implements code and logic within its assigned files, including runnable-app support such as `.vscode/launch.json` (`cwd` of `${workspaceFolder}/app`, opening `index.html`), and validates before reporting. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash | Handles UI/UX, accessibility, and visual design: a polished, responsive dashboard with project cards, status badges, priority treatment, and `.dashboard` / `.project-card` CSS hooks. | `.github/agents/designer.agent.md` |

All agents leave git operations (stage, commit, push) to me, driven through Copilot CLI prompts.
