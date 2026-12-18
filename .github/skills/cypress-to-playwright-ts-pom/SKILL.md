---
name: cypress-to-playwright-ts-pom
description: >-
  Convert Cypress UI, API, and hybrid test suites of any organization pattern
  (Page Object, App Actions, Custom Commands, Cucumber preprocessor, component
  tests mixed with e2e) into a Playwright TypeScript Page Object Model
  framework. Use when migrating Cypress to Playwright, rewriting cy.get/cy.request
  specs as @playwright/test POM, converting Cypress custom commands to fixtures
  or page methods, or building a hybrid Playwright POM project from a Cypress repo.
compatibility: Works with Claude Code, GitHub Copilot coding agent, and Agent Skills-compatible tools. Requires Node.js/npm or permission to scaffold a TypeScript Playwright project.
---

# Cypress → Playwright TypeScript POM

Migrate **Cypress** (UI / API / hybrid) automation into a **Playwright Test + TypeScript Page Object Model** project. Preserve test intent; replace Cypress commands/chaining with Playwright locators, fixtures, and API clients.

## When to use

- User asks to convert Cypress → Playwright (TypeScript)
- Repo contains `cypress/`, `cy.get`, `cy.request`, custom commands, or Cucumber+Cypress
- Mixed UI + API (`cy.request` / `cy.intercept`) suites need one Playwright TS POM layout
- Any pattern: raw specs, Page Objects, App Actions, Custom Commands, Screenplay-like, BDD

## Defaults (override only if user specifies)

| Choice | Default |
|--------|---------|
| Language | TypeScript |
| Runner | `@playwright/test` |
| Pattern | Page Object Model (POM) + fixtures |
| Custom commands | Page methods, fixtures, or `support/helpers` — **not** a Cypress-like global `cy` |
| Component tests | Convert only if user asks; default focus = **e2e** |
| BDD | Keep Gherkin only if required; else map to `test.describe` / `test` |
| Package manager | Match repo; else **npm** |

## Progress checklist

```
Conversion Progress:
- [ ] 1. Inventory Cypress suite
- [ ] 2. Scaffold Playwright TS POM target
- [ ] 3. Map support / commands / hooks
- [ ] 4. Convert pages / components (via playwright-locator-harvester)
- [ ] 5. Convert UI specs
- [ ] 6. Convert API / request specs
- [ ] 7. Convert hybrid + intercept flows
- [ ] 8. Port env, fixtures data, plugins
- [ ] 9. Smoke validate
- [ ] 10. Report gaps / manual follow-ups
```

## Workflow

### 1. Inventory Cypress suite

Scan for:

- Cypress major version (9.x vs 10+ `cypress.config`)
- E2E vs component test folders
- Patterns: POMs under `pages/`, App Actions, `Cypress.Commands.add`
- Selectors: `data-cy`, `cy.get`, `cy.contains`, Testing Library commands
- API: `cy.request`, `cy.api` plugins
- Network: `cy.intercept` / `cy.route` (legacy)
- Auth: `cy.session`, programmatic login, `cy.setCookie`
- BDD: cucumber preprocessor / feature files
- Plugins: grep, allure, xpath, real-events, file-upload
- CI: parallelization, dashboard recording (Playwright has no Cypress Dashboard — map to HTML/trace/CI artifacts)

Produce inventory: #UI specs, #API specs, #hybrid, custom commands list, plugins to replace.

Read [references/framework-patterns.md](references/framework-patterns.md).

### 2. Scaffold Playwright TS POM target

See [references/pom-structure.md](references/pom-structure.md):

```text
playwright-tests/
  package.json
  playwright.config.ts
  tsconfig.json
  src/
    fixtures/test-fixtures.ts
    pages/
    components/
    api/
    tests/ui|api|hybrid/
    support/config|data|helpers/
```

```bash
npm init playwright@latest
# or: npm i -D @playwright/test typescript && npx playwright install
```

Prefer a **new** Playwright tree (or `e2e/` beside Cypress during migration). Do not leave `cy.*` in converted specs.

### 3. Map support / commands / hooks

| Cypress | Playwright |
|---------|------------|
| `support/e2e.ts` imports | fixtures + `playwright.config.ts` |
| `Cypress.Commands.add('login')` | `LoginPage` method or fixture `storageState` / `login` fixture |
| `before` / `beforeEach` | `globalSetup`, fixture, or `test.beforeEach` |
| `Cypress.env` | `process.env` + config `use` |
| `cypress/fixtures/*.json` | `src/support/data/` or `fs` read; Playwright also has test fixtures (different meaning) |
| Plugins in `setupNodeEvents` | Playwright config + reporters; rewrite node tasks as helpers |

Full command map: [references/cypress-playwright-mapping.md](references/cypress-playwright-mapping.md).

### 4. Convert pages / components (POM rules)

**Locators:** load and follow skill `playwright-locator-harvester` for every control. Prefer role/label over copying deep `cy.get` CSS chains; map `data-cy` via `getByTestId` + `testIdAttribute`. Include a harvest table in the conversion summary.

- Page class constructor takes `Page`
- Locators as readonly fields; public methods = actions/queries
- Custom command used as `cy.login()` → fixture or page/flow helper
- Assertions stay in specs via `expect` (Playwright)
- Low-confidence only: legacy selector + `TODO(locator)`

### 5. Convert UI specs

- `describe` / `it` → `test.describe` / `test`
- Chain of Cypress commands → `await` Playwright calls (async/await everywhere)
- `cy.visit` → `page.goto`
- Retries: Playwright `expect` auto-wait; remove unnecessary `cy.wait(ms)`
- `.only` / `.skip` → `test.only` / `test.skip`

### 6. Convert API specs

- `cy.request` → `request` fixture / `APIRequestContext` wrapped in `api/*Client`
- Prefer POM-style API clients for reuse (same as UI pages)

### 7. Convert hybrid + intercept

| Cypress | Playwright |
|---------|------------|
| `cy.request` arrange + UI assert | API client + page expects |
| `cy.intercept` mock | `page.route` |
| `cy.intercept` spy / wait | `page.waitForRequest` / `waitForResponse` or route handler |
| `cy.session` | `storageState` + `globalSetup` or fixture |

Details: [references/api-and-hybrid.md](references/api-and-hybrid.md).

### 8. Port env, data, plugins

- `cypress.env.json` / `CYPRESS_*` → `.env` / `PLAYWRIGHT_*` / config
- File upload plugins → `setInputFiles`
- `cy.xpath` → role/test-id first; `xpath=` only if required
- Grep tags → Playwright annotations / `--grep` / projects
- Remove Cypress Dashboard assumptions; use Playwright HTML report + traces

### 9. Validate

1. `npx playwright test` — smoke 1 UI, 1 API, 1 hybrid
2. Compare critical assertions to Cypress source
3. Fix flaky waits by strengthening locators, not adding sleeps

### 10. Deliverable summary

Inventory vs converted counts, command→helper map, plugin replacements, smoke commands, remaining Cypress-only features (e.g. some component-test setups).

## Conversion rules (non-negotiable)

1. **Preserve behavior** — same flows and assertion meaning
2. **POM always** — thin specs; pages/api clients own selectors and requests
3. **No `cy` in converted code**
4. **Async/await** — no Cypress command queue
5. **No fixed `wait(ms)`** unless documenting a non-UI side effect (prefer event waits)
6. **Do not invent coverage**
7. **Secrets out of source**

## Out of scope (unless user expands)

- Keeping Cypress as runner with Playwright as a library
- Full Cypress component-testing migration (ask first)
- Cypress Dashboard / Cloud recording feature parity
- Non-TS targets (this skill is **TypeScript** Playwright)

## Additional resources

- **Shared locator harvest (required for UI):** skill `playwright-locator-harvester`
- Command mapping: [references/cypress-playwright-mapping.md](references/cypress-playwright-mapping.md)
- Target POM layout: [references/pom-structure.md](references/pom-structure.md)
- API + intercept/hybrid: [references/api-and-hybrid.md](references/api-and-hybrid.md)
- Source patterns: [references/framework-patterns.md](references/framework-patterns.md)
- Before/after samples: [examples.md](examples.md)
