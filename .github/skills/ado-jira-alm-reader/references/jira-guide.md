# Jira reader guide

## Artifact map

| Need | Jira / Atlassian artifact |
|------|---------------------------|
| Requirements | Epic, Story, Task, Bug, Initiative (Advanced Roadmaps) |
| Test plan | Xray / Zephyr / other test apps; or custom “Test” types |
| Pipeline | Often GitHub/Azure/Bitbucket/Jenkins linked via development panel — summarize links |
| Release | Fix Version / Release; Jira Releases UI; related Bitbucket/GitHub deploy |

## What to extract

### Issues

- Key (`PROJ-123`), Type, Summary, Status, Priority
- Description; Acceptance Criteria (custom field if present)
- Epic link / Parent; Sub-tasks
- Labels, Components, Fix versions, Sprint
- Links: Blocks, Tests, “is tested by”, etc.

### Test management (when installed)

**Xray (typical):** Test, Test Set, Test Plan, Test Execution; Cucumber/steps; requirement coverage.

**Zephyr (typical):** Test cases in cycle/folder; executions; traceability to stories.

If no test app: list QA-named issues and state coverage is informal.

### Pipeline

- Development panel: builds, PRs, commits (names/status only)
- Linked CI badges or Automation for Jira notes — high level

### Release

- Fix Version name, start/release date, status (released/unreleased)
- Issues in that version (filter by user scope)
- Related release notes field if present

## Access tips

- Atlassian MCP / Jira tools when available
- JQL examples (read-only intent):
  - `project = PROJ AND sprint in openSprints()`
  - `project = PROJ AND fixVersion = "1.2.0"`
  - `\"Epic Link\" = PROJ-100` or `parent = PROJ-100`
- URL: `https://{site}.atlassian.net/browse/PROJ-123`
- CSV/Excel export from issue navigator when MCP blocked

## Common pitfalls

- AC in Confluence only — fetch linked page if user allows; else note gap
- “Release” means Fix Version in Jira, not ADO Release — name the model
- Test apps differ by site — detect issue types before assuming Xray fields
