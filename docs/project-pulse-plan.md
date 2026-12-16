# Project Pulse Implementation Plan

## Summary

Build Mona’s lightweight static Project Pulse dashboard. It will show project cards with owners, statuses, recent activity, priorities, and contributor-friendly summaries in an accessible, responsive layout.

## Team responsibilities

- **Orchestrator:** Coordinates phases, assigns non-overlapping file scopes, delegates work, and verifies the integrated result; does not implement the dashboard.
- **Planner:** Researches requirements and repository patterns, identifies dependencies and edge cases, and maintains the implementation plan and validation expectations.
- **Designer:** Owns `app/styles.css`; defines information hierarchy, accessible and responsive visual design, project-card layout, status badges, priority treatment, readable spacing, and the `.dashboard` and `.project-card` hooks.
- **Coder:** Owns `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`; implements semantic dashboard markup and data rendering, deterministic valid project data, and the VS Code preview configuration.

## Ordered implementation steps and file assignments

### 1. Confirm contracts
Review `.github/project-pulse-brief.md`. Agree on the JSON shape (`projects` array with `name`, `owner`, `status`, `recentActivity`, and `priority`) and CSS hooks before HTML work. Orchestrator coordinates; Planner identifies any gaps.

### 2. Build independent foundations in parallel

- **Designer — `app/styles.css`:** Create polished, responsive styling with clear hierarchy, readable contrast and spacing, visible status and priority treatments, rounded cards, shadows, and the `.dashboard` and `.project-card` selectors.
- **Coder — `app/project-data.json`:** Add deterministic representative project records using the agreed schema; keep the file valid strict JSON.
- **Coder — `.vscode/launch.json`:** Add strict JSON for the **Run Project Pulse Dashboard** configuration. Set `cwd` to `${workspaceFolder}/app` and configure the preview to serve that directory and open `index.html` rather than a directory listing. Choose deterministic command, port, and URL settings consistent with repository tooling.

### 3. Implement dashboard markup and rendering

**Coder — `app/index.html`:** Use the exact title `Project Pulse`; link `styles.css`; load `project-data.json`; render project cards showing name, owner, status, recent activity, priority, and contributor-friendly summary. Use semantic structure and accessible text, and show a useful error state if the data cannot be loaded or is invalid. Match the agreed JSON contract and Designer’s CSS hooks.

**Dependencies:** This step depends on the agreed schema and CSS hooks from Step 1, plus the data and styling deliverables from Step 2.

### 4. Integrate and verify

**Orchestrator:** Check all four files together, confirm file ownership was respected, and review the rendered dashboard and launch experience.

## Dependencies and parallel-work decisions

Step 1 is the prerequisite for implementation because it establishes the shared schema and styling hooks. After that, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` can be produced concurrently: their file scopes are independent. `app/index.html` must follow the agreed contracts and depend on the data and styling deliverables. Integration review follows all four files.

## Edge cases

- Keep JSON strict and make field names consistent across data and rendering.
- Ensure long names and activity summaries wrap without breaking the card layout.
- Do not convey status or priority by color alone.
- Handle missing/malformed data or load failures with an explicit, useful error state.
- Preserve readability and card reflow at narrow viewport widths.
- Ensure the launch configuration opens the app page, not a directory listing.

## Validation expectations

- Confirm all four assigned files exist and no unrelated files changed.
- Parse `app/project-data.json` and `.vscode/launch.json` as strict JSON.
- Check the HTML title, stylesheet link, data loading, semantic/accessibility structure, and rendering of every required project field.
- Confirm `.dashboard` and `.project-card` hooks, responsive rules, readable contrast, and clear status/priority treatments in CSS.
- Run the **Run Project Pulse Dashboard** configuration and confirm it serves from `app/` and opens `index.html` with the dashboard visible.
- Review the integrated result at desktop and narrow viewport widths.
