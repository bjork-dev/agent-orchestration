# Project Pulse Dashboard: Implementation Plan

## Summary
Build a small static dashboard in `app/` that shows project cards from `app/project-data.json`. It follows `.github/project-pulse-brief.md` and the roles in `docs/agent-team.md`. The repo has no existing app code, so the patterns to follow are the agent definitions and the brief.

- **Coder** owns structure, logic, data and the launch config.
- **Designer** owns styling only.
- Both work against a fixed contract: class names and a JSON shape.
- The launch config serves `app/` over HTTP and opens `index.html`, not a directory listing.

## File assignments (one owner per file)
| File | Owner | Notes |
|---|---|---|
| `app/index.html` | **Coder** | Markup skeleton, `<link>` to the CSS, and the inline `<script>` rendering logic |
| `app/project-data.json` | **Coder** | Data, strict JSON |
| `.vscode/launch.json` | **Coder** | Strict JSON with no comments, `cwd` = `${workspaceFolder}/app`, opens `index.html` |
| `app/styles.css` | **Designer** | All visual design |
| `docs/project-pulse-plan.md` | Planner (this document) | Nobody else touches it |

Do not create other files. Keep the rendering script inline in `index.html` rather than a separate `app.js`, which keeps ownership clean. Designer must not edit HTML, and Coder must not edit CSS.

## Contracts (agree before parallel work)
**Data shape.** `app/project-data.json` has a top-level `{ "projects": [ ... ] }`. Each project has these string fields:

- `name`
- `owner`
- `status`
- `recentActivity`
- `priority`

The brief also asks for a short contributor-friendly summary. Add an optional `summary` field and treat it as optional in the rendering code (see Decisions 1).

**Allowed values (lowercase, fixed).**
- `status`: `active`, `at-risk`, `blocked`, `on-hold`, `completed`
- `priority`: `high`, `medium`, `low`

**DOM and CSS hooks.** The Coder emits these and the Designer styles them.

- `.dashboard`: root container and card grid.
- `.dashboard-header`: page title and summary counts.
- `.project-card`: one `<article>` per project.
- `.project-card__title`, `.project-card__owner`, `.project-card__activity`, `.project-card__summary`
- `.status-badge` with a modifier `.status-badge--<status>`, for example `.status-badge--at-risk`.
- `.priority` with a modifier `.priority--<priority>`.
- `.state-message` for empty and error text, and `.state-message--error`.
- Unknown values get `.status-badge--unknown` and `.priority--unknown`.

Class names are lowercase, hyphenated slugs of the data value. Unknown values use the fallback class and display the raw text.

## Ordered implementation steps
1. **Contract freeze (Orchestrator, sequential).** Give both agents the hooks, data shape and allowed values above.
2. **Phase A, in parallel:**
   - **Coder A1:** write `app/project-data.json` with 5–6 realistic projects. Include at least one for each status and priority. Include one long name and one long activity string, and one project with no `summary`, to exercise the edge cases.
   - **Coder A2:** write `app/index.html`. It needs semantic structure (`<header>`, `<main class="dashboard">`), a viewport meta tag, `lang="en"`, and a `<link>` to `styles.css`. The script fetches `project-data.json`, validates it and renders cards with `textContent`, not `innerHTML`. It also handles the empty, error and unknown-value states. The same agent does A1 and A2 so the data and the render code stay consistent.
   - **Designer A3:** write `app/styles.css` against the hooks only. See Designer responsibilities.
   - **Coder A4:** write `.vscode/launch.json`. It can follow A1–A2 in the same Coder pass.
3. **Phase B, integration check (Orchestrator, sequential).** Load the page, confirm class names match between HTML and CSS, and run the validations below.
4. **Phase C, fixes (only if needed).** Send each fix to the owner of the file with the defect. Do not run Designer and Coder on the same file.

## Designer responsibilities (`app/styles.css` only)
- **Layout.** `.dashboard` is a CSS grid with `repeat(auto-fill, minmax(~280px, 1fr))` and consistent gaps. Style the header and summary area. Use a single column on mobile, and check around 360px, 768px and 1280px.
- **Cards.** `.project-card` gets rounded corners, a subtle shadow, padding, and a hover or focus lift. Add `overflow-wrap: anywhere` or line clamping so long titles don't break the layout. Cards need equal-height rows.
- **Status badges.** One colour per status, shown as a pill. Don't rely on colour alone: the badge text carries the meaning. Style `--unknown` as a neutral grey.
- **Priority treatment.** Make `high` visually dominant, for example with a coloured left border or accent on the card plus a labelled chip. Medium and low are progressively quieter. Style `.priority--unknown` neutrally.
- **Accessibility.**
  - Text contrast of at least 4.5:1, and 3:1 for UI components.
  - Visible `:focus-visible` outlines.
  - `prefers-reduced-motion` respected.
  - Optionally add `prefers-color-scheme`.
  - Use relative units.
  - Don't hide information with `display: none`.
- **Empty and error states.** Style `.state-message` and `.state-message--error`.
- **Report.** The Designer reports design decisions and files touched, and does not edit HTML.

## Coder responsibilities
- **`app/index.html`.**
  - Use semantic markup: one `<h1>`, `<h2>` or `<h3>` per card title, and a `<ul>` or `<article>` list.
  - Add a live region (`role="status"` / `aria-live="polite"`) for loading and error messages.
  - Render deterministically in file order.
  - Render a label before each value (for example "Owner:") so the card makes sense with CSS off.
  - Make errors explicit and informative.
  - Add a `<noscript>` message.
- **`app/project-data.json`.** Strict JSON, with no comments or trailing commas.
- **`.vscode/launch.json`.**
  - Strict JSON, `"version": "0.2.0"`.
  - Include a configuration named exactly **Run Project Pulse Dashboard**.
  - Set `cwd` to `${workspaceFolder}/app`.
  - Serve `app/` with a static server on a fixed port, and open `http://localhost:<port>/index.html`.
  - Use a deterministic port (for example 8080).
  - Proposed approach: `type: node-terminal` running `python3 -m http.server 8080`, with `cwd` set as above. Add a `serverReadyAction` with `action: openExternally` and `uriFormat: "http://localhost:%s/index.html"`. The file name is in the URL so there's no directory listing.
  - Python 3 is available in the devcontainer (see Decisions 2). Fallback only if that changes: `npx http-server -p 8080`.
- **Rules.** Don't edit CSS and don't commit.

## Dependencies
- A2 (HTML) and A3 (CSS) depend on the **class-name contract**, not on each other's files.
- A2 depends on the **data-shape contract**, and A1 produces to the same shape.
- A4 depends only on the file path `app/index.html` and the fixed port (see Decisions 3).
- Phase B depends on all of Phase A.

## Parallel and sequential decisions
- **Parallel:** Designer (`styles.css`) and Coder (`index.html`, `project-data.json`, `launch.json`) have disjoint file sets. They only share the written contract, so no merge conflicts are possible.
- **Sequential:** The contract freeze comes first, because changing a class name afterwards breaks both sides. The integration check comes after both finish. Fixes go back to the owning agent one at a time.
- **Inside the Coder's work:** HTML, JSON and launch config are small, and the Coder can do them in one pass. Splitting them across agents buys nothing and risks contract drift.

## Edge cases
- **Empty data.** If `projects` is `[]`, show a friendly "No projects yet" message in `.state-message`. Don't render an empty grid.
- **Bad data.** If `projects` is missing or not an array, show an error. Skip or flag entries that aren't objects, and show "Unknown" or "—" for missing fields.
- **Long titles and activity.** Wrap, don't overflow. Allow long unbroken strings.
- **Unknown status or priority.** Fall back to the `--unknown` class and show the raw value. Normalise case and spaces when building the slug. Never inject the raw value into a class name without sanitising it.
- **Loading over `file://`.** `fetch()` of a local JSON file is blocked by browsers when the page is opened directly. The error state must say to run the "Run Project Pulse Dashboard" launch config or a local HTTP server. That is why the launch config serves over HTTP.
- **Fetch failures.** Handle non-200 responses and JSON parse errors. Show the message in the live region and don't leave the page blank.
- **XSS.** Use `textContent`.
- **Missing optional `summary`.** Omit the element.
- **Port already in use.** Note it in the Coder's report.

## Validation expectations
- **JSON validity.** Run `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json`, or `node -e "JSON.parse(require('fs').readFileSync(...))"`. For `launch.json`, also `grep -n '//'` to confirm no comments. Confirm the `projects` array exists and each entry has all five required fields.
- **Launch config.** Confirm `name`, `cwd` = `${workspaceFolder}/app` and the `index.html` URL. Start the server and run `curl -s http://localhost:8080/index.html | head` to confirm HTML, not a directory listing. Run `curl -I` against `project-data.json` and check for a 200.
- **Rendering.** Load the page over HTTP and confirm the card count equals `projects.length`. Check that each card shows all fields, that badges render for every status, and that there are no console errors. Temporarily test empty data and a bogus status in a scratch copy, not the committed file.
- **Responsive.** Check at about 360px, 768px and 1280px with no horizontal scroll, and confirm the grid collapses.
- **Accessibility basics.**
  - Keyboard tab order and visible focus.
  - One `<h1>`, and a sensible heading order.
  - Contrast spot-checks.
  - Badges and priority readable without colour.
  - `lang` and the viewport meta tag are set.
  - Zoom to 200% without breakage.
- **Hygiene.** Run `git status` to confirm only the four assigned files plus the plan are changed. Nothing is staged or committed.

## Decisions
1. **`summary`:** include it as an OPTIONAL string field in the data shape. Most seed projects should have one; one should omit it to exercise the edge case.
2. **Static server:** use `python3 -m http.server 8080` in `.vscode/launch.json`. python3 3.12.1 confirmed available (node v22.15.0 is also available). If python3 were ever missing, fall back to `npx http-server -p 8080`.
3. **Port:** fixed port 8080. No plain "open file" fallback, because `fetch()` fails over `file://`.
4. **No embedded-data fallback for `file://`.** Keep a single source of truth in `app/project-data.json`; the error state tells the user to use the launch config.
5. **No filter or sort controls.** Keep the dashboard lightweight: header with summary counts, plus the card grid.
