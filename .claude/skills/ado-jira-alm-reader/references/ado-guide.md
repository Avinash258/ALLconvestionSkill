# Azure DevOps reader guide

## Artifact map

| Need | ADO artifact |
|------|----------------|
| Requirements | Work items: Epic, Feature, User Story / PBI, Bug, Task |
| Test plan | Test Plans → Suites → Test Cases; Configurations |
| Pipeline | Pipelines (YAML) / Classic builds |
| Release | Releases (classic) or multi-stage YAML environments |

## What to extract

### Work items

- ID, Work Item Type, Title, State, Reason
- Area Path, Iteration Path
- Description, Acceptance Criteria (often HTML — convert to bullets)
- Priority, Severity, Tags
- Relations: Parent/Child, Related, Tested By / Tests

### Test Plans

- Plan name/ID, area/iteration
- Suite hierarchy (static / requirement-based / query-based)
- Case ID, title, steps (action / expected), priority
- Automation status (Automated / Not Automated) if present
- Links from requirement-based suites to PBIs

### Pipelines

- Pipeline name/ID, folder, repo + default branch
- Triggers (CI, PR, schedule) — high level
- Stages/jobs names; highlight **test** jobs (Playwright, VSTest, npm test)
- Published artifacts / test results publish tasks
- Variable **group names** and parameter **names** only

### Releases / environments

- Release definition or environment names (Dev, QA, Staging, Prod)
- Stage order and approval gates (approvers as roles/groups, not personal data dump)
- Build pipeline that feeds the release
- Work items / commits listed on a release when available

## Access tips

- MCP Azure DevOps tools when available (prefer over raw REST)
- `az boards work-item show --id`
- `az pipelines runs list` / show
- Exports: query → CSV; Test Plan → export if MCP unavailable
- URL patterns: `https://dev.azure.com/{org}/{project}/_workitems/edit/{id}`

## Common pitfalls

- AC buried in Description — still extract
- Requirement-based suites empty until stories linked
- Multi-stage YAML “release” lives in pipeline, not classic Release hub — say which model you found
