# Project Pulse final handoff

Mona's Project Pulse dashboard was built with GitHub Copilot CLI in a Codespace, using a custom agent team defined in `.github/agents/`.

## Agent team

| Agent | Role in this build |
| --- | --- |
| Orchestrator | Coordinated the work, split it into phases, and set file scopes for each specialist. |
| Planner | Researched the repository and wrote the plan in `docs/project-pulse-plan.md`. |
| Designer | Created the polished visual design in `app/styles.css` and gave accessibility and structure guidance for the page. |
| Coder | Implemented `app/project-data.json`, `app/index.html`, and `.vscode/launch.json`. |

## What was built

- `app/index.html`: page titled "Project Pulse". It links `styles.css`, fetches `project-data.json`, and renders one `.project-card` per project showing status, `recentActivity`, and priority. It has loading, empty, and error states, and inserts all values with `textContent`.
- `app/styles.css`: styling with `.dashboard` and `.project-card`, rounded corners (`border-radius`), shadows (`box-shadow`), a responsive grid, status badge and priority colors, a dark theme, visible focus, and reduced-motion support.
- `app/project-data.json`: a top-level `projects` array with 5 projects. Each has `name`, `owner`, `status`, `recentActivity`, and `priority`, and most have a `summary`.
- `.vscode/launch.json`: strict JSON with no comments.

## How to run

1. Open Run and Debug in VS Code.
2. Select the launch configuration "Run Project Pulse Dashboard" (defined in `.vscode/launch.json`).
3. It runs `python3 -m http.server 5500` from `${workspaceFolder}/app` and opens `http://localhost:%s/index.html` through `serverReadyAction`, so the dashboard opens instead of a directory listing.

If port 5500 is already in use, stop the other process first.

## Validation results

Checked on review:

- `app/project-data.json` and `.vscode/launch.json` both parse as valid JSON.
- All 5 projects have non-empty `name`, `owner`, `status`, `recentActivity`, and `priority`. All four statuses and all three priorities appear.
- `app/index.html` has the exact title "Project Pulse", references `styles.css` and `project-data.json`, and uses the `project-card` class.
- `app/styles.css` includes the `.dashboard` and `.project-card` selectors, `border-radius`, `box-shadow`, and responsive rules (grid `auto-fill` plus `@media` queries).
- `.vscode/launch.json` is named "Run Project Pulse Dashboard", uses the command `python3 -m http.server 5500`, has `cwd` of `${workspaceFolder}/app`, and opens `http://localhost:%s/index.html`.
- A temporary server run from `app/` returned HTTP 200 for `index.html`, `styles.css`, and `project-data.json`.

Not verified:

- The page was not rendered in a browser, so card layout, colors, and contrast (the Designer's AA figures are estimates) have not been checked visually.
- The launch configuration was not run in VS Code.
- The `file://` error state and the data error states were not exercised.

## Notes for handoff

- Agents did not stage, commit, or push anything; git operations stay with the learner through Copilot CLI.
- Suggested next steps: run the launch configuration, review the dashboard at 375, 768, and 1280 px widths, and check contrast and keyboard focus.
- Open choices from the plan: `summary` is optional, status and priority values were chosen by the Planner, and the launch type is the built-in `node-terminal`.
