---
name: ado-jira-alm-reader
description: >-
  Read and structure Azure DevOps (ADO) and Jira ALM context—requirements and
  work items, test plans/suites/cases, pipelines, and releases—into agent-ready
  briefs for testing, automation, or delivery. Use when the user asks to read
  ADO or Jira requirements, fetch test plans, summarize pipelines or releases,
  pull user stories/epics, or build context from ADO/Jira for Playwright or QA
  work.
compatibility: Works with Claude Code, GitHub Copilot coding agent, and Agent Skills-compatible tools. Prefer Atlassian/Azure DevOps MCP or CLI when configured; otherwise use exports, URLs, or pasted artifacts the user provides.
---

# ADO / Jira ALM Reader

Read **Azure DevOps** and/or **Jira** artifacts and produce a structured **ALM brief** (requirements, test plan, pipeline, release). Do not invent backlog items; only extract what is evidenced. Prefer MCP/CLI over scraping.

## When to use

- Read requirements / user stories / epics / features from **Jira** or **ADO**
- Pull **test plans**, suites, test cases (ADO Test Plans; Jira + Xray/Zephyr/etc.)
- Summarize **pipelines** (build/CI) and **releases** / versions / deployment stages
- Gather context before automation (Playwright skills), BA/refinement, or release QA

## Defaults

| Choice | Default |
|--------|---------|
| Systems | Detect from URL/project (`dev.azure.com` → ADO; `atlassian.net` → Jira) |
| Output | Single ALM brief (see template) |
| Depth | Linked children + acceptance criteria; not entire org backlog |
| Secrets | Never print PATs/tokens; use configured auth only |
| Scope | Only IDs/filters the user names (sprint, release, plan, epic) |

## Progress checklist

```
ALM Read:
- [ ] 1. Identify system(s) + auth path (MCP/CLI/export)
- [ ] 2. Resolve scope (epic/sprint/release/plan/pipeline)
- [ ] 3. Read requirements / work items
- [ ] 4. Read test plan / cases (if in scope)
- [ ] 5. Read pipeline + release (if in scope)
- [ ] 6. Trace links (story ↔ tests ↔ build ↔ release)
- [ ] 7. Emit ALM brief + gaps / open questions
```

## Workflow

### 1. Identify system & access

| Signal | System |
|--------|--------|
| `dev.azure.com`, `visualstudio.com`, WIT, Test Plans | **ADO** |
| `atlassian.net`, `jira.`, issue keys `PROJ-123` | **Jira** |
| Both mentioned | Read both; one brief with sections |

Access order:

1. Configured **MCP** (Azure DevOps / Atlassian) — for ADO prefer **Entra OAuth / `az login`**, not PAT  
   → [references/ado-auth-without-pat.md](references/ado-auth-without-pat.md)
2. **CLI** (`az login` then `az boards` / `az pipelines`; Jira CLI) if available
3. User-provided **exports** (CSV/Excel/PDF/markdown) or pasted issue text
4. If blocked on auth: ask for export or ID list — do not invent data; do not demand a PAT if interactive/`azcli` can work

Details: [references/ado-guide.md](references/ado-guide.md), [references/jira-guide.md](references/jira-guide.md).

### 2. Resolve scope

Ask only if missing. Capture:

- Project / board / Jira project key
- Epic / Feature / Initiative IDs **or** sprint/iteration **or** release/version name
- Test plan ID / name (if QA scope)
- Pipeline name/ID and/or release definition (if CI/CD scope)

### 3. Read requirements

Extract per work item:

| Field | Notes |
|-------|--------|
| ID + type | Story, Bug, Feature, Epic, PBI, etc. |
| Title | As-is |
| State / status | |
| Priority / severity | if present |
| Description | Summarize; keep AC verbatim when short |
| Acceptance criteria | Checklist form |
| Links | Parent, children, “tested by”, relates to |
| Labels/tags/area/iteration | |

Normalize into a common model: [references/normalized-model.md](references/normalized-model.md).

### 4. Read test plan

| Source | Read |
|--------|------|
| ADO Test Plans | Plan → Suites → Cases; steps, expected, configs, links to PBIs |
| Jira + Xray / Zephyr / Maestro | Test issue types, plans/executions, steps, cover links |
| Plain Jira “Test” issues | Treat as cases; note missing plan structure |

Output: suites tree + case inventory + coverage vs requirements (covered / orphan / untested story).

### 5. Read pipeline & release

**Pipeline (CI/CD build):** name, path/repo trigger, stages/jobs (high level), test tasks (VSTest, Playwright, etc.), artifacts, variable groups **names only** (not secret values).

**Release / CD:** definition or environment sequence (Dev→QA→Prod), approvals gates, which build feeds it, linked work items if shown.

Keep this **operational summary** — not a full YAML dump unless user asks.

### 6. Traceability

Build a simple matrix when data allows:

```text
Requirement/Story → Test Case(s) → Pipeline (test job) → Release/environment
```

Mark gaps: story with no tests; tests with no story; release with no linked work items.

### 7. Emit ALM brief (required)

```markdown
# ALM brief

## Scope
- Systems: ADO | Jira | both
- Filters: …

## Requirements
| ID | Type | Title | State | AC summary | Links |
|----|------|-------|-------|------------|-------|

## Test plan
- Plan: …
- Suites: …
| Case ID | Title | Suite | Linked requirements | Automation status |
|---------|-------|-------|---------------------|-------------------|

## Coverage gaps
- Untested requirements: …
- Orphan tests: …

## Pipeline
- Name / ID: …
- Triggers: …
- Stages / test jobs: …
- Artifacts: …

## Release
- Name / version: …
- Environments / sequence: …
- Approvals: …
- Linked work items: …

## Traceability
[short matrix or bullets]

## Open questions / access gaps
- …

## Suggested next skills
- Playwright conversion / review skills if automation follows
- `pre-pr-review` when implementation is ready
```

Full template: [references/brief-template.md](references/brief-template.md). Examples: [examples.md](examples.md).

## Rules (non-negotiable)

1. **Evidence only** — no fabricated stories, steps, or pass rates
2. **No secrets** — never echo PATs, connection strings, or variable values marked secret
3. **Respect scope** — do not dump entire projects
4. **Cite IDs/URLs** for every requirement and test case listed
5. **State uncertainty** when MCP/export incomplete
6. **Do not change** ADO/Jira data unless the user explicitly asks to update items

## Out of scope (unless user expands)

- Creating/updating work items or test results (read-only by default)
- Running pipelines or deploying releases
- Full Confluence wiki dump (link only unless asked to read specific pages)

## Additional resources

- **ADO login without PAT:** [references/ado-auth-without-pat.md](references/ado-auth-without-pat.md)
- ADO fields & APIs mindset: [references/ado-guide.md](references/ado-guide.md)
- Jira / Xray-Zephyr: [references/jira-guide.md](references/jira-guide.md)
- Normalized model: [references/normalized-model.md](references/normalized-model.md)
- Brief template: [references/brief-template.md](references/brief-template.md)
- Examples: [examples.md](examples.md)
