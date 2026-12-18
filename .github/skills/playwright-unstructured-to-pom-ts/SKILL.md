---
name: playwright-unstructured-to-pom-ts
description: >-
  Convert unstructured or poorly organized Playwright Test suites into a
  best-practice Playwright TypeScript Page Object Model framework. Use when
  Playwright specs embed selectors, lack pages/fixtures, mix API calls in tests,
  duplicate flows, use brittle locators, or the user asks to refactor Playwright
  to POM, clean up Playwright structure, or standardize an existing Playwright
  TypeScript project.
compatibility: Works with Claude Code, GitHub Copilot coding agent, and Agent Skills-compatible tools. Requires an existing Playwright TypeScript (or JS) repo or permission to restructure one.
---

# Unstructured Playwright → Best-Practice TypeScript POM

Refactor an **existing Playwright** suite into a **clean TypeScript POM + fixtures** layout. Preserve test intent and coverage; fix structure, locators, and reuse. This is **not** a Selenium/Cypress/Tosca migration — source is already Playwright.

## When to use

- Specs contain raw `page.locator` / `getBy*` chains with little or no page objects
- Duplicated login/navigation blocks across files
- JS Playwright tests should become **TypeScript** POM
- API `request` calls scattered in UI specs without `api/` clients
- Mixed styles: some POM, some inline; inconsistent folders; no fixtures
- User asks to “clean up”, “POM-ify”, or “best-practice” an existing Playwright project

## Defaults (override only if user specifies)

| Choice | Default |
|--------|---------|
| Language | TypeScript |
| Runner | Keep `@playwright/test` |
| Pattern | POM + fixtures + thin specs |
| Locators | Skill `playwright-locator-harvester` (required) |
| API | `api/*Client` + `request` fixture |
| Folder layout | See [references/target-structure.md](references/target-structure.md) |
| Breakage | Prefer incremental move; keep tests green in slices |

## Progress checklist

```
Refactor Progress:
- [ ] 1. Inventory current Playwright layout & smells
- [ ] 2. Agree target structure (or use default)
- [ ] 3. Introduce fixtures + BasePage (non-breaking)
- [ ] 4. Harvest locators + extract pages/components
- [ ] 5. Extract api clients + flows
- [ ] 6. Slim specs (UI / API / hybrid folders)
- [ ] 7. Port config, env, global setup/storageState
- [ ] 8. Remove dead helpers / duplicate waits
- [ ] 9. Smoke + targeted regression
- [ ] 10. Report before/after + remaining debt
```

## Workflow

### 1. Inventory smells

Flag:

| Smell | Signal |
|-------|--------|
| Selector soup | Many locators inside `test()` bodies |
| No POM | Missing `pages/` or page classes unused |
| God specs | Huge files, many unrelated flows |
| Copy-paste auth | Login UI repeated |
| Sleep / weak waits | `waitForTimeout`, fixed delays |
| Brittle locators | Absolute xpath, long CSS, raw `nth` |
| API in UI tests | `request.get/post` without clients |
| JS-only | `.js` specs without types |
| Fixture underuse | Only default `page`; no custom fixtures |
| Config clutter | Hardcoded URLs/secrets in specs |

Read [references/smell-catalog.md](references/smell-catalog.md).

### 2. Target structure

Default layout: [references/target-structure.md](references/target-structure.md).

If a partial POM already exists, **extend it** — do not rename everything without cause.

### 3. Fixtures first

Add `src/fixtures/test-fixtures.ts` extending `test` with pages/api. Migrate specs to import from fixtures gradually so behavior stays stable.

### 4. Extract pages (with locator harvester)

**Required:** load skill `playwright-locator-harvester` for every locator moved into pages/components.

Rules:

- One page per UI surface; constructor `(page: Page)`
- Private `Locator` fields; public async actions/queries
- Specs only orchestrate + `expect`
- Improve locators while extracting (do not move brittle selectors unchanged if a better strategy exists)
- Include harvest table in the summary for changed controls

### 5. Extract API + flows

- Repeated `request.*` → `api/*Api.ts`
- Multi-page sequences (login, checkout) → `flows/` or page methods
- Prefer `storageState` over UI login in every test when auth is only a precondition

### 6. Slim and sort specs

```text
tests/ui/       # UI-only
tests/api/      # API-only
tests/hybrid/   # API arrange + UI assert (etc.)
```

Keep test titles; preserve `test.describe` grouping when meaningful. Convert `.js` → `.ts` when touching files.

### 7. Config & data

- Centralize `baseURL`, timeouts, `testIdAttribute`, trace/screenshot in `playwright.config.ts`
- Move JSON blobs to `support/data/`
- Secrets → env only

### 8. Delete debt

Remove unused page methods, duplicate helpers, and `waitForTimeout` replaced by `expect` / event waits. Do not delete skipped tests without noting them.

### 9. Validate

1. `npx playwright test` smoke (auth, one CRUD UI, one API if present)
2. Run the same grep/shard the team uses in CI if known
3. Confirm no `waitForTimeout` introduced; confirm fixtures import path consistent

### 10. Deliverable summary

- Smell inventory vs fixed counts
- New folder map
- Locator harvest table (from harvester)
- Remaining debt (unconverted files, low-confidence locators)

## Conversion rules (non-negotiable)

1. **Preserve coverage** — same scenarios unless user approves drops
2. **Thin specs + POM** — no new selector soup
3. **Use `playwright-locator-harvester`** for UI locators
4. **No sleep-based sync**
5. **Incremental safety** — prefer file-by-file or folder-by-folder green refactors
6. **Do not invent product tests**
7. **Secrets out of source**

## Out of scope (unless user expands)

- Migrating from Selenium/Cypress/Tosca (use those dedicated skills)
- Changing assertion product behavior “to make tests pass”
- Full rewrite of application under test
- Mandating Cucumber/BDD when the suite is plain Playwright

## Additional resources

- **Locator harvest (required):** skill `playwright-locator-harvester`
- Target layout: [references/target-structure.md](references/target-structure.md)
- Smell catalog: [references/smell-catalog.md](references/smell-catalog.md)
- Refactor patterns: [references/refactor-patterns.md](references/refactor-patterns.md)
- Before/after: [examples.md](examples.md)
