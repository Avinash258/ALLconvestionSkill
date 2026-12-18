---
name: tosca-to-playwright-ts-pom
description: >-
  Convert Tricentis Tosca UI, API, and hybrid test assets of any organization
  pattern (Modules, Reusable TestStepBlocks, TestCaseDesign, ExecutionLists,
  Classic/TBox engines, API Engine) into a Playwright TypeScript Page Object
  Model framework. Use when migrating Tosca to Playwright, exporting or
  rewriting Tosca TestCases as @playwright/test specs, mapping Modules to page
  objects, converting Tosca API tests to APIRequestContext, or building a hybrid
  Playwright POM project from Tosca repositories.
compatibility: Works with Claude Code, GitHub Copilot coding agent, and Agent Skills-compatible tools. Requires Node.js/npm or permission to scaffold a TypeScript Playwright project. Tosca Commander/DEX access optional if exports or screenshots of Modules/TestCases are provided.
---

# Tosca → Playwright TypeScript POM

Migrate **Tricentis Tosca** (UI / API / hybrid) automation into a **Playwright Test + TypeScript Page Object Model** project. Preserve business intent of TestCases; replace Tosca Modules/engines with Playwright pages, fixtures, and API clients.

## When to use

- User asks to convert Tosca → Playwright (TypeScript)
- Inputs include Tosca Modules, TestCases, TestStepBlocks, TestCaseDesign, ExecutionLists, or exports (Excel/CSV/JSON/XML/PDFs/screenshots)
- Mixed UI + API Engine / API Scan suites need one Playwright TS POM layout
- Any Tosca pattern: classic Modules, TBox, Reusable TestStepBlocks, Business TestCases, TemplateInstances, Libraries

## Defaults (override only if user specifies)

| Choice | Default |
|--------|---------|
| Language | TypeScript |
| Runner | `@playwright/test` |
| Pattern | Page Object Model (POM) + fixtures |
| Module → code | One **Page** (or Component) per Tosca Module / major UI map |
| TestCase → code | One `test()` (or `test.describe` for folders) per leaf TestCase |
| API tests | `APIRequestContext` clients under `api/` |
| Data | Tosca TestCaseDesign / buffers → fixtures, JSON, or env |
| Package manager | Match repo; else **npm** |

## Progress checklist

```
Conversion Progress:
- [ ] 1. Inventory Tosca assets
- [ ] 2. Scaffold Playwright TS POM target
- [ ] 3. Map Modules → pages/components (via playwright-locator-harvester)
- [ ] 4. Map steplibraries / TestStepBlocks → methods / helpers
- [ ] 5. Convert UI TestCases → specs
- [ ] 6. Convert API TestCases → api specs
- [ ] 7. Convert hybrid flows
- [ ] 8. Port data (TCD, buffers, TDS) + config
- [ ] 9. Smoke validate
- [ ] 10. Report gaps / manual follow-ups
```

## Workflow

### 1. Inventory Tosca assets

Collect whatever is available (live workspace, subset export, or documentation):

| Tosca artifact | What to extract |
|----------------|-----------------|
| Modules / ModuleAttributes | Control names, tech IDs, steering params, hierarchy |
| Reusable TestStepBlocks | Shared flows (login, navigation) |
| TestCases / folders | Business flow, order of steps, expected results |
| TestCaseDesign / Instances | Data variants, equivalence classes |
| ExecutionLists | Smoke vs regression sets, run order |
| API Modules / API Engine | Endpoints, methods, payloads, verifications |
| Buffers / TDS / Config params | Dynamic values, environments |
| Recovery / Clean-up Scenarios | Teardown hooks |

Produce an inventory table: #Modules, #UI TestCases, #API TestCases, #hybrid, #Reusable Blocks, engines (HTML/TBox/API/Mobile).

Read [references/tosca-concepts.md](references/tosca-concepts.md) for concept mapping.

**If only partial exports exist:** convert what is evidenced; mark unverified steers/selectors as `TODO(selector)`.

### 2. Scaffold Playwright TS POM target

Same layout as other TS skills — see [references/pom-structure.md](references/pom-structure.md):

```text
playwright-tests/
  package.json
  playwright.config.ts
  tsconfig.json
  src/
    fixtures/test-fixtures.ts
    pages/          # from Tosca Modules
    components/     # nested/reusable UI fragments
    api/            # from API Engine modules
    tests/ui|api|hybrid/
    support/config|data|helpers/
```

```bash
npm init playwright@latest
# or: npm i -D @playwright/test typescript && npx playwright install
```

### 3. Map Modules → pages / components

**Locators:** load and follow skill `playwright-locator-harvester` for every ModuleAttribute. Do not keep XScan absolute XPath when role/label/test-id works. Include a harvest table in the conversion summary.

Rules:

- **Module** (page-level or dialog) → `pages/<Name>Page.ts`
- **Nested / toolbar / repeating block** → `components/<Name>.ts`
- **ModuleAttribute** → private `Locator` via harvester priority (role → label → test id → …)
- **ActionMode** on attributes → page methods or expect calls (see mapping below)
- Do **not** recreate Tosca’s steering XML 1:1; produce maintainable Playwright locators
- Low-confidence only: temporary selector + `TODO(locator)`

ActionMode → Playwright:

| Tosca ActionMode | Playwright |
|------------------|------------|
| Input | `fill` / `selectOption` / `setInputFiles` / `check` |
| Select | `click` on option or `selectOption` |
| Verify | `expect(locator).toHaveText / toBeVisible / toHaveValue` |
| Buffer | read value → variable / fixture alias |
| WaitOn | `expect(...).toBeVisible({ timeout })` or `waitForURL` |
| Modify / Insert / Exclude | structural data ops → API or UI helpers (document) |
| Click / X | `click` / clear |

Details: [references/tosca-playwright-mapping.md](references/tosca-playwright-mapping.md).

### 4. Map Reusable TestStepBlocks → methods

- Login / Navigate / Common verify blocks → methods on pages or `support/flows/`
- Prefer **page methods** for UI; reserve `flows/` for multi-page business sequences reused across tests
- Recovery scenarios → `test.afterEach` / fixture teardown / dedicated cleanup helpers

### 5. Convert UI TestCases → specs

- Folder path in Tosca → `test.describe` nesting or directory under `tests/ui/`
- Leaf TestCase → `test('...', async ({ ... }) => { ... })`
- Steps calling Modules → page/component method calls in order
- Verify steps → `expect` in the spec (or page query + expect)
- Conditions / If-statements / loops in Tosca → TS `if` / `for` (keep logic explicit)
- Manual / exploratory-only steps → comment + skip or `test.fix` with reason

### 6. Convert API TestCases

- API Module / request step → method on `api/<Resource>Api.ts`
- Verify response code/body → `expect(response.status())` + JSON asserts
- See [references/api-and-hybrid.md](references/api-and-hybrid.md)

### 7. Convert hybrid flows

Typical Tosca patterns:

1. API Engine creates data → UI Module verifies  
2. UI login buffers token/cookie → API steps use buffer  
3. Shared test configuration params for UI + API base URLs  

Map to Playwright fixtures sharing config and optional `storageState`.

### 8. Port data & config

| Tosca | Playwright TS |
|-------|----------------|
| TestCaseDesign instances | `test.each` / data JSON under `support/data/` |
| Buffer values | TS variables, fixtures, or `testInfo.attach` |
| TCP / test configuration parameters | `playwright.config.ts` `use` + env (`.env`) |
| TDS / Test Data Service | Export to JSON/CSV fixtures; do not require TDS at runtime |
| XL sheets linked to TCD | Prefer JSON; keep CSV if already tabular |

Never commit secrets from Tosca (passwords in Modules/TCD); use env vars.

### 9. Validate

1. `npx playwright test` smoke: 1 login UI, 1 API, 1 hybrid (if present)
2. Resolve `TODO(selector)` with user/app inspection
3. Enable trace/screenshot on failure in config

### 10. Deliverable summary

Report: inventory vs converted counts, Module→Page map, smoke commands, unresolved steers, ExecutionLists not yet mapped to CI projects.

## Conversion rules (non-negotiable)

1. **Preserve business intent** of TestCases — same flows and verifications
2. **POM always** — Modules become pages/components; specs stay thin
3. **No Tosca runtime dependency** in the new project (no TC-Shell required to run converted tests)
4. **No sleep-based sync** — use Playwright auto-wait + `expect`
5. **Do not invent coverage** — convert evidenced cases; flag missing Module details
6. **Selectors: improve when safe** — prefer getByRole/getByTestId over opaque Tosca XPath/tech-IDs when the UI allows
7. **Secrets out of source**

## Out of scope (unless user expands)

- Tosca DEX / Distributed Execution infrastructure itself
- SAP/Mainframe/non-web engines without a Playwright-capable UI (flag and skip)
- Mobile Tosca engines → unless user also wants Playwright mobile (limited)
- Full Tosca → Playwright **Java/C#** (this skill is **TypeScript** only)
- Rebuilding Tosca Commander project structure inside git as a requirement

## Additional resources

- **Shared locator harvest (required for UI):** skill `playwright-locator-harvester`
- Concept map: [references/tosca-concepts.md](references/tosca-concepts.md)
- Step/ActionMode mapping: [references/tosca-playwright-mapping.md](references/tosca-playwright-mapping.md)
- Target POM layout: [references/pom-structure.md](references/pom-structure.md)
- API + hybrid: [references/api-and-hybrid.md](references/api-and-hybrid.md)
- Before/after samples: [examples.md](examples.md)
