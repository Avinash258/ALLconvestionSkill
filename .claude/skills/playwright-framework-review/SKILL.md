---
name: playwright-framework-review
description: >-
  Review an existing Playwright Test framework for gaps and improvement areas
  against best-practice TypeScript POM standards—structure, locators,
  fixtures, API/hybrid design, flakiness, config, CI, and security. Use when the
  user asks for a Playwright framework review, audit, maturity assessment, gap
  analysis, or suggestions to improve a Playwright TypeScript project.
compatibility: Works with Claude Code, GitHub Copilot coding agent, and Agent Skills-compatible tools. Requires access to the Playwright project files (config, tests, pages, CI).
---

# Playwright Framework Review

Audit a Playwright project and produce a **gap analysis + prioritized improvements**. Compare against best-practice POM + fixtures patterns (aligned with `playwright-unstructured-to-pom-ts` and `playwright-locator-harvester`). Do **not** rewrite the suite unless the user asks; this skill **reviews and recommends**.

## When to use

- User asks to review / audit / assess a Playwright framework
- Need gaps, risks, flaky patterns, or maturity score
- Before or after a migration (Selenium/Cypress/Tosca → Playwright)
- PR or repo health check focused on test architecture (not product bug review)

## Defaults

| Choice | Default |
|--------|---------|
| Primary target | Playwright **TypeScript** + `@playwright/test` only |
| Output | Executive summary + scored dimensions + prioritized backlog |
| Code changes | **Suggest only** unless user says “implement” |
| Locators | Evaluate using `playwright-locator-harvester` priority rules |

## Progress checklist

```
Review Progress:
- [ ] 1. Scope & inventory
- [ ] 2. Score each dimension
- [ ] 3. Collect evidence (file paths + short snippets)
- [ ] 4. Rate gaps (P0–P3)
- [ ] 5. Write improvement backlog
- [ ] 6. Optional: map fixes to other skills
```

## Workflow

### 1. Scope & inventory

Scan the repo for:

- `playwright.config.*`, `package.json` / `.csproj`
- `tests/` / `e2e/` / `src/tests`, `pages/`, `fixtures/`, `api/`, `components/`
- Auth: `global-setup`, `storageState`, `.auth/`
- CI: GitHub Actions / Azure / other running Playwright
- Reporters, retries, shards, env samples

Note stack: TypeScript (preferred) vs JavaScript, approximate #specs, POM present or not. Flag C# Playwright as out-of-standard for this skill kit (TS-only target).

### 2. Score dimensions

Score each **0–5** (0 = missing/critical, 5 = excellent). Rubric: [references/review-rubric.md](references/review-rubric.md).

| Dimension | What “good” looks like |
|-----------|-------------------------|
| **Structure / POM** | Thin specs; pages/components; clear UI/API/hybrid split |
| **Locators** | Role/label/test-id first; few xpath/nth; `TODO(locator)` rare |
| **Fixtures & reuse** | Custom fixtures; no copy-paste login; flows or storageState |
| **Waits & stability** | No `waitForTimeout`; event/expect-based sync; isolation |
| **API & hybrid** | API clients; clear real vs mocked (`route`) intent |
| **Config & env** | `baseURL`, timeouts, trace/screenshot; secrets not in git |
| **Data & isolation** | Unique data; parallel-safe; no shared mutable state |
| **CI & reporting** | Shards/retries; HTML/blob/trace artifacts; stable scripts |
| **Types & quality** | TypeScript; consistent imports; lint if present |
| **Security & hygiene** | No credentials in repo; `.auth` gitignored; safe prod guards |

Cross-check locators with skill `playwright-locator-harvester` principles.

### 3. Evidence

For every finding, cite **path** (and line range when helpful). Prefer patterns over listing every occurrence (e.g. “12 specs use `waitForTimeout`”).

### 4. Gap severity

| Level | Meaning |
|-------|---------|
| **P0** | Security, suite won’t run, or systemic flake risk blocking CI |
| **P1** | Architecture debt that will scale poorly (selector soup, no POM) |
| **P2** | Quality/consistency (folder tidy, reporter, types) |
| **P3** | Nice-to-have (docs, extra projects, polish) |

### 5. Output format (required)

Deliver exactly this structure:

```markdown
# Playwright framework review

## Summary
[2–4 sentences: maturity, top risks, biggest win]

## Maturity score
| Dimension | Score (0–5) | Notes |
|-----------|-------------|-------|
| Structure / POM | | |
| Locators | | |
| Fixtures & reuse | | |
| Waits & stability | | |
| API & hybrid | | |
| Config & env | | |
| Data & isolation | | |
| CI & reporting | | |
| Types & quality | | |
| Security & hygiene | | |
| **Overall (avg)** | | |

## Gaps
| ID | Severity | Dimension | Gap | Evidence | Recommendation |
|----|----------|-----------|-----|----------|----------------|
| G1 | P0 | ... | ... | `path` | ... |

## Improvement backlog
1. **[P0]** ... — effort: S/M/L — skill: `...` (if any)
2. **[P1]** ...
...

## Suggested next skills
- `playwright-unstructured-to-pom-ts` — if structure/POM weak
- `playwright-locator-harvester` — if locators brittle
- (migration skills only if legacy tools still present)

## Out of scope / not assessed
[e.g. product coverage adequacy, visual design of app]
```

Templates + examples: [references/report-template.md](references/report-template.md), [examples.md](examples.md).

### 6. Map fixes to skills

| Gap type | Suggest skill |
|----------|----------------|
| Selector soup / no POM | `playwright-unstructured-to-pom-ts` |
| Brittle locators | `playwright-locator-harvester` |
| Still Cypress/Selenium/Tosca mixed in | matching conversion skill |

Only recommend implementation when user asks; otherwise stop at the report.

## Review rules (non-negotiable)

1. **Evidence-based** — no vague “improve quality” without paths/patterns
2. **Prioritize** — P0/P1 first in backlog
3. **Actionable** — each gap has a concrete recommendation
4. **Do not rewrite** the framework in this skill unless explicitly requested
5. **Do not invent** missing product test cases as “gaps” unless user asks for coverage analysis
6. **Flag secrets** immediately as P0

## Additional resources

- Scoring rubric: [references/review-rubric.md](references/review-rubric.md)
- Report template: [references/report-template.md](references/report-template.md)
- Common findings: [references/common-gaps.md](references/common-gaps.md)
- Examples: [examples.md](examples.md)
- Related: `playwright-locator-harvester`, `playwright-unstructured-to-pom-ts`
