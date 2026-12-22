# Project Pulse implementation plan

## Goal

Build a lightweight, polished static dashboard that helps Mona's contributors
quickly see which projects are active, who owns them, their status, recent
activity, and priority or risk. Present the information in readable, visible
project cards with a short contributor-friendly summary, accessible status and
priority cues, and a responsive layout.

## Responsibilities

- **Orchestrator:** Coordinate the Planner, Designer, and Coder; keep file
  assignments explicit; order work by dependencies; integrate and validate the
  result. The Orchestrator does not implement the dashboard.
- **Designer:** Set the information hierarchy and visual direction, including
  accessible status and priority treatment, readable spacing, responsive
  behavior, and polished card styling. Provide design guidance to the Coder;
  do not edit implementation files in this plan.
- **Coder:** Implement the assigned dashboard and launch files, respecting the
  design guidance and data contract. Keep the implementation deterministic and
  testable, validate it, and report files changed and results.

## Phases and file assignments

### 1. Confirm the design and implementation contract

The Orchestrator uses this plan and the Project Pulse brief to confirm the data
fields, required UI hooks, launch settings, and validation criteria.

- **Designer assignment:** Provide layout, accessibility, responsive, and
  visual guidance; no repository files.
- **Coder assignment:** None yet.
- **Dependency:** Complete this contract before implementation assignments.

### 2. Prepare independent data and launch files

The Designer can develop design guidance while the Coder prepares the data and
launch configuration: these files have separate scopes and do not depend on the
visual layout.

- **Coder — `app/project-data.json`:** Create valid JSON with a top-level
  `projects` array. Each project must include `name`, `owner`, `status`,
  `recentActivity`, and `priority`, with representative values suitable for
  visible dashboard cards. Include a short contributor-friendly `summary` for
  each project as well.
- **Coder — `.vscode/launch.json`:** Create strict JSON (no comments) with a
  `Run Project Pulse Dashboard` configuration. Set `cwd` to
  `${workspaceFolder}/app`, `command` to `python3 -m http.server 5500`, and
  `serverReadyAction` to open `http://localhost:%s/index.html`.
- **Dependency:** The data field contract is fixed by the brief. The launch
  configuration is independent of the page implementation, but must serve from
  `app/` and open `index.html`, not the directory listing.

### 3. Implement the page and presentation

After the Designer's direction and the data contract are ready, the Coder
implements the page and styles. Keep these tasks sequential within the Coder
assignment so the stylesheet follows the page's semantic structure and hooks.

- **Coder — `app/index.html`:** Build the accessible dashboard document with
  the required title `Project Pulse`. Load the project data and present its
  required fields as visible project cards, including status and priority cues
  and contributor-friendly context. Use semantic landmarks and headings, and
  ensure the page works when served from the `app/` directory.
- **Coder — `app/styles.css`:** Create the polished, readable, responsive
  presentation guided by the Designer. Include the required `.dashboard` and
  `.project-card` selectors, clear status badges and priority treatment,
  readable spacing, and visible focus states. Do not rely on color alone to
  communicate status or priority.
- **Dependency:** The page consumes the data contract from `project-data.json`.
  The stylesheet follows the page structure and its `.dashboard` and
  `.project-card` hooks.

### 4. Integrate and validate

The Orchestrator verifies the four assigned files together and reports the
validation outcome and handoff. Fix any mismatch within the owning file scope.

- **File owners:** Coder owns all four implementation files; Orchestrator
  performs integration checks and does not implement them.
- **Dependency:** Run after the page, styles, data, and launch configuration
  are complete.

## Parallel and sequential work decisions

- In Phase 2, the Designer's visual/accessibility guidance and the Coder's
  preparation of `app/project-data.json` and `.vscode/launch.json` may run in
  parallel: the scopes are separate and neither workstream depends on the
  other's output.
- The Coder must wait for the data contract before finalizing how the page
  presents project fields, and must use the Designer's guidance before
  finalizing the visual presentation.
- Implement `app/index.html` before `app/styles.css` so the styles target the
  actual semantic markup and required class hooks. Keep these related files in
  one sequential Coder assignment to avoid conflicting edits.
- Run integration validation only after all four files are present. Do not
  parallelize work that edits the same file.

## Dependencies and requirements

- `app/index.html` presents data shaped by `app/project-data.json`; project
  cards visibly show name, owner, status, recent activity, priority, and a
  short contributor-friendly summary.
- `app/styles.css` styles the page structure, including `.dashboard` and
  `.project-card`, and provides responsive, accessible visual treatment.
- `.vscode/launch.json` serves from `${workspaceFolder}/app` and opens
  `index.html` using the required server command and URL.
- No additional build system or framework is needed; the deliverable is a
  small static app.

## Validation expectations

- Confirm all four assigned files exist and both JSON files parse as strict
  JSON; ensure `app/project-data.json` has a top-level `projects` array and
  every project has all five required fields and a short `summary`.
- Check that `app/index.html` has the exact title `Project Pulse`, loads the
  project data, and renders visible cards containing all required project
  information and each short summary. Confirm semantic structure, accessible
  text cues, and no reliance on color alone.
- Check that `app/styles.css` includes `.dashboard` and `.project-card`, and
  that the layout remains readable and usable at narrow and wide viewport
  sizes, including visible keyboard focus.
- Inspect `.vscode/launch.json` for the exact configuration name, working
  directory, command, and `serverReadyAction` URL required above.
- Start the dashboard through the launch configuration (or run its server
  command from `app/`) and verify that it opens the Project Pulse page at
  `http://localhost:5500/index.html`, rather than a server directory listing.
- Report the files validated, checks performed, and any remaining issues; do
  not stage, commit, or push.
