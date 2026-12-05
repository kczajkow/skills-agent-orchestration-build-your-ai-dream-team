# Project Pulse Dashboard: Implementation Plan

## Summary

**Goal:** Build Mona's **Project Pulse** dashboard as a small static app. It shows contributors which projects are active, who owns each one, its status, recent activity, and priority or risk, using project cards, status badges, and a responsive layout.

**Deliverables:**

| File | Purpose |
| --- | --- |
| `app/project-data.json` | The project data, with a top-level `projects` array |
| `app/index.html` | Page markup plus a small inline script that loads the data and builds the cards |
| `app/styles.css` | Polished, responsive, accessible styling with `.dashboard` and `.project-card` hooks |
| `.vscode/launch.json` | Strict JSON (no comments). Launch config **Run Project Pulse Dashboard** serves `app/` and opens `index.html` |

**Repository findings:**

- `app/` does not exist yet. `.vscode/` exists and already has `tasks.json`, which must not be changed.
- The Codespace uses `mcr.microsoft.com/devcontainers/universal:2`, so `python3` and Node are available. Only the Copilot and GitHub Actions extensions are installed, so the Python debugger extension can't be assumed.
- The Step 3 workflow (`.github/workflows/3-step.yml`) checks for exact text in the files, case-insensitively. It does not run the app.

**Agent roles (from `.github/agents/`):**

- **Orchestrator:** splits the work into phases and enforces file ownership. Does not implement.
- **Designer:** layout, visual hierarchy, accessibility, and all of `app/styles.css`. Gives guidance on the `app/index.html` structure.
- **Coder:** `app/project-data.json`, `app/index.html` (markup and script), and `.vscode/launch.json`. Validates before reporting.
- No agent stages, commits, or pushes. The learner does that through Copilot CLI.

---

## Phase 0: Shared contract

All implementation tasks follow this contract so they can run in parallel without touching each other's files.

### Data contract (`app/project-data.json`)

- The top level is an object with one key, `projects`, holding an array of 4-6 projects.
- Required string fields for every project: `name`, `owner`, `status`, `recentActivity`, `priority`.
- Optional string field: `summary`, a short contributor-friendly description. Show it only if present.
- Allowed `status` values: `On Track`, `At Risk`, `Blocked`, `Completed`. Use each at least once.
- Allowed `priority` values: `High`, `Medium`, `Low`. Use each at least once.

### CSS class contract (shared by `app/index.html` and `app/styles.css`)

| Element | Class(es) |
| --- | --- |
| Main page wrapper | `.dashboard` |
| Header area (title "Project Pulse" and tagline) | `.dashboard-header` |
| Optional summary counts | `.dashboard-summary`, `.summary-item` |
| Card grid (a list) | `.project-grid` |
| One card per project (list item containing an article) | `.project-card` |
| Card title, owner, activity, summary | `.project-name`, `.project-owner`, `.project-activity`, `.project-summary` |
| Status badge | `.status-badge` plus one of `.status-on-track`, `.status-at-risk`, `.status-blocked`, `.status-completed`, `.status-unknown` |
| Priority indicator | `.priority` plus one of `.priority-high`, `.priority-medium`, `.priority-low`, `.priority-unknown` |
| Loading, empty, and error messages | `.dashboard-message`, `.dashboard-message--error` |

A value becomes a modifier class by lowercasing it, replacing spaces with `-`, and adding the prefix (`At Risk` becomes `status-at-risk`). Any value not in the allowed list gets the `-unknown` modifier.

### Launch contract (`.vscode/launch.json`)

- Strict JSON with no comments or trailing commas. `"version": "0.2.0"` and one entry in `configurations`.
- `name`: `Run Project Pulse Dashboard`
- `type`: `node-terminal` (built into VS Code, no extra extension needed)
- `request`: `launch`
- `command`: `python3 -m http.server 5500`
- `cwd`: `${workspaceFolder}/app`, so the served root is the app folder, not a directory listing.
- `serverReadyAction`:
  - `action`: `openExternally`
  - `pattern`: a regex that matches Python's startup line and captures the port, e.g. `Serving HTTP on .* port (\d+)` (escaped for JSON)
  - `uriFormat`: `http://localhost:%s/index.html`

---

## Ordered implementation steps

### Step 1: Data file (Coder)

- **File:** `app/project-data.json`. Coder owns it.
- **Coder:** write realistic data for Mona's team following the data contract. Include at least one long project name, one long `recentActivity`, and one project without a `summary`. Check that it parses as JSON.
- **Designer:** none. May suggest summary wording during review.

### Step 2: Launch configuration (Coder)

- **File:** `.vscode/launch.json`. Coder owns it. Do not touch `.vscode/tasks.json`.
- **Coder:** create it exactly as the launch contract describes and check that it parses as JSON.
- **Designer:** none.

### Step 3: Stylesheet (Designer)

- **File:** `app/styles.css`. Designer owns it; Coder has no write access.
- **Designer:**
  - Define colors, spacing, and type sizes as CSS variables in `:root`. Use readable system fonts.
  - Style `.dashboard` with a max width, centered, with comfortable padding.
  - Lay out `.project-grid` with CSS Grid (`repeat(auto-fill, minmax(280px, 1fr))` plus a gap): one column on phones, several on wider screens.
  - Style `.project-card` with `border-radius`, `box-shadow`, padding, and a hover/focus-within lift. Disable motion under `prefers-reduced-motion`.
  - Make status badges pill-shaped, each status with its own color pair meeting WCAG AA contrast (4.5:1). The text label always stays visible so meaning never depends on color alone.
  - Show priority with a left border accent or tag, with a stronger treatment for `High`.
  - Use a neutral style for `-unknown` modifiers.
  - Wrap long words with `overflow-wrap: anywhere`. Give focus a visible outline.
  - Optional: dark mode via `prefers-color-scheme`.
- **Coder:** none.

### Step 4: Page markup and script (Coder, following Designer's guidance)

- **File:** `app/index.html`. Coder owns it.
- **Designer, before or alongside:** give written guidance, not edits:
  - Landmarks: `header`, `main`, and an `h1` with the text "Project Pulse".
  - A `ul`/`li` card list, each card an `article` with an `h2` for the project name.
  - Status badge shows its text label, not just a color.
  - Card information order: name, status, owner, priority, recent activity, summary.
  - `aria-live="polite"` on the loading/error message area.
- **Coder:**
  - `<!doctype html>` with `lang="en"`, a viewport meta tag, and `<title>Project Pulse</title>`. Link `styles.css`.
  - A `.dashboard` wrapper holding the header, optional summary area, an empty `.project-grid`, and a message area.
  - A small inline script runs `fetch('project-data.json')`, checks `response.ok`, reads the `projects` array, and creates one `.project-card` per project with status, owner, priority, and recentActivity. The word `recentActivity` must appear literally in the script, because the Step 3 check looks for it.
  - Insert all values with `textContent`, never `innerHTML`.
  - Show loading, empty, and error states (see Edge cases).
  - No external libraries, build step, or CDN.

### Step 5: Integration review (Designer, then Coder)

- **Designer:** run the app and review layout, contrast, keyboard focus, and responsiveness at 375, 768, and 1280 px. Write up issues. Designer may edit only `app/styles.css`; `app/index.html` fixes go to Coder as a list.
- **Coder:** apply the `app/index.html` fixes, then run the full validation checklist.

### Step 6: Orchestrator sign-off

- **Orchestrator:** confirms every validation item passed, summarizes what each agent did, and hands off to the learner for git operations.

---

## File assignments and ownership

| File | Owner (writes) | Guidance only | Step |
| --- | --- | --- | --- |
| `app/project-data.json` | Coder | | 1 |
| `.vscode/launch.json` | Coder | | 2 |
| `app/styles.css` | Designer | | 3, 5 |
| `app/index.html` | Coder | Designer (structure, accessibility, hierarchy) | 4, 5 |
| `.vscode/tasks.json`, `.github/**`, `docs/agent-team.md` | Not to be modified | | |

Each file has exactly one writer at any time.

---

## Dependencies

| Step | Depends on | Why |
| --- | --- | --- |
| 1 Data | Phase 0 contract | Field names and allowed values |
| 2 Launch | Phase 0 contract | Port, working folder, and URL |
| 3 Styles | Phase 0 contract | Class names and modifiers |
| 4 HTML | Phase 0 contract and Designer's structure guidance; Step 1 helps for testing but isn't required to start | The script reads the data fields; the markup uses the CSS classes |
| 5 Review | Steps 1-4 complete | A rendered page is needed |
| 6 Sign-off | Step 5 | Final validation |

---

## Parallel vs sequential work decisions

**Phase A (parallel, after Phase 0):** file scopes do not overlap.

- Coder: `app/project-data.json` and `.vscode/launch.json` (Steps 1-2)
- Designer: `app/styles.css` (Step 3), and the structure guidance for `app/index.html`

**Phase B (sequential):**

- Coder: `app/index.html` (Step 4). Needs the Designer's guidance and is best tested against real data from Step 1. It may overlap with Step 3 styling since the files differ and the class contract is fixed, but running after Phase A is the safest ordering.

**Phase C (sequential):**

- Designer's review (edits `app/styles.css` only), then Coder's fixes in `app/index.html` and the final validation run.

**Never in parallel:** two agents writing the same file, or Designer editing `app/index.html` while Coder is working on it.

---

## Edge cases to handle

1. **Opening via `file://`:** `fetch` fails. Show a clear error such as "Open with the Run Project Pulse Dashboard launch configuration" instead of a blank page.
2. **Fetch failure or non-OK response:** show the error state and log details to the console.
3. **Malformed JSON, or `projects` missing or not an array:** show the error state; no uncaught errors.
4. **Empty `projects` array:** show a friendly empty message such as "No active projects yet".
5. **Missing or empty field on a project:** show "Not provided" and still render the card.
6. **Unknown status or priority value:** use the neutral `-unknown` badge and still show the raw text.
7. **Long text:** wraps without breaking the card or grid.
8. **Script injection through data:** prevented by using `textContent` only.
9. **Port 5500 already in use:** the server fails to start and the browser never opens. Stop the earlier preview or the process holding the port.
10. **Codespaces:** `localhost:5500` is forwarded automatically, and `openExternally` opens the forwarded URL. A popup blocker may need to be allowed.
11. **`serverReadyAction` pattern:** must match Python's real startup line ("Serving HTTP on ... port 5500 ...").
12. **Directory listing:** serving from `app/` and opening `/index.html` explicitly avoids it.
13. **Accessibility:** badge text always visible, AA contrast, visible focus, reduced motion respected.
14. **Layout widths:** one column at 320-375 px with no horizontal scrolling.

---

## Validation expectations

### Automated checks (Coder; no app server needed)

- `python3 -m json.tool app/project-data.json` succeeds.
- `python3 -m json.tool .vscode/launch.json` succeeds, proving no comments or trailing commas.
- A short script confirms every item in `projects` has all five required fields as non-empty strings.
- Text checks that mirror `.github/workflows/3-step.yml`:

| File | Required text |
| --- | --- |
| `app/index.html` | `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority` |
| `app/styles.css` | `.dashboard`, `.project-card`, `border-radius`, `box-shadow` |
| `app/project-data.json` | `projects`, `name`, `owner`, `status`, `recentActivity`, `priority` |
| `.vscode/launch.json` | `Run Project Pulse Dashboard`, `index.html` (plus `${workspaceFolder}/app`, `python3 -m http.server 5500`, `http://localhost:%s/index.html`) |

### Runtime checks

- Start `python3 -m http.server 5500` from inside `app/`. `/index.html`, `/styles.css`, and `/project-data.json` each return 200. Stop the server afterwards.
- In VS Code, Run and Debug, **Run Project Pulse Dashboard** opens the browser at `/index.html` and shows the dashboard, not a directory listing.
- One card per project, each showing status, owner, priority, and recent activity.

### Designer review checks

- The first screen clearly reads as the Project Pulse dashboard.
- Badges are distinct and readable; priority is easy to spot.
- Layout works at 375, 768, and 1280 px.
- Focusable elements are reachable with Tab, with visible focus.
- Contrast is AA or better.

### Error-path checks

- Temporarily break the data file's JSON (in a scratch copy), confirm the error message appears, then restore it.
- Opening `index.html` directly (`file://`) shows the friendly error.

### Do not use as a pass/fail gate

`scripts/validate-exercise.sh` checks the exercise template itself and fails once learner files such as `app/*` and `.vscode/launch.json` are tracked in git. Use the checks above instead.

---

## Open questions

1. **Optional `summary` field:** the brief asks for a short contributor-friendly summary but lists only five required fields. This plan makes `summary` optional.
2. **Allowed status and priority values:** the chosen values are the Planner's suggestion; Mona's team may prefer others.
3. **Launch type:** `node-terminal` is used because it's built in. `debugpy` would need the Python extension, which isn't in the devcontainer.
4. **Dark mode:** optional, at the Designer's discretion.
