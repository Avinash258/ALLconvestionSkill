# Tosca concepts → Playwright TS

## Artifact map

| Tosca | Playwright TypeScript |
|-------|------------------------|
| Module (UI) | `pages/*Page.ts` or `components/*` |
| ModuleAttribute | `Locator` field + action method / expect |
| Reusable TestStepBlock | Page method or `support/flows/*.ts` |
| TestCase | `test()` in `*.spec.ts` |
| TestCase folder | `test.describe` or folder under `tests/` |
| ExecutionList | Playwright project, grep tag, or CI job subset |
| TestCaseDesign / Template | Data files + `for` / `test.each` |
| TemplateInstance | One parameterized iteration |
| Buffer | Local variable / fixture value |
| TCP (configuration params) | `process.env` + `playwright.config.ts` |
| Library | Shared `pages/` / `api/` / `support/` package |
| Scratchbook | Do not convert (adhoc); only formal TestCases |
| Clean-up / Recovery Scenario | `afterEach` / fixture teardown |
| API Module / API Engine step | `api/*Api.ts` method |
| XScan / TBox steers | Source for locator candidates (re-evaluate in browser) |

## Engines

| Engine | Conversion stance |
|--------|-------------------|
| HTML / XBrowser / TBox web | First-class → Playwright |
| API Engine | First-class → `APIRequestContext` |
| Mobile | Optional Playwright mobile; confirm with user |
| SAP / Host / non-web | Out of scope — report as blocked |
| Database engine | Map to TS DB client only if user provides connection approach; else flag |

## Organization patterns

### Business-focused TestCases

High-level steps calling Reusable Blocks → specs call `flows` + pages; keep names close to Tosca TestCase titles.

### Technical TestCases (step = ModuleAttribute)

Flatten into page methods; avoid one Playwright line per Attribute if a single method expresses the business action (`loginAs` vs three raw fills).

### Library-heavy reuse

Shared Modules across apps → shared `pages` package; app-specific Tests only in `tests/`.

### Branching / conditional logic

Tosca IF / expressions → explicit TypeScript control flow. Prefer readability over emulating Tosca expression syntax.
