# Cypress organization patterns → conversion tactics

## Raw specs (commands in tests)

**Signals:** long `cy.get` chains inside `it` blocks; little reuse.

**Action:** Extract pages while converting. Specs should only orchestrate + expect.

## Page Object already present

**Signals:** `cypress/pages/*` classes using `cy` inside methods.

**Action:** Keep class shapes; swap `cy` for `this.page.locator` / methods with `async/await`. Constructor takes `Page`.

## App Actions

**Signals:** functions like `login()`, `createTodo()` using `cy`, imported into specs.

**Action:** Map to `flows/` or page methods + fixtures. Prefer pages for UI; flows for multi-page sequences.

## Custom Commands

**Signals:** `Cypress.Commands.add`, `cy.login()`, TypeScript `Chainable` augmentations.

**Action:**

| Command type | Target |
|--------------|--------|
| UI interaction | Page / component method |
| Auth bootstrap | `storageState` / auth fixture |
| API helper | `api/*Api.ts` |
| Utility (parse, date) | `support/helpers` pure functions |

Do not recreate a global `cy`-like chain API.

## Cucumber / BDD preprocessor

**Signals:** `*.feature`, step defs calling Cypress.

**Action:** Default convert scenarios to `test.describe` / `test`. If Gherkin must stay, rebind steps to Playwright pages (note tooling separately).

## cy.session-heavy suites

**Action:** Prefer Playwright `storageState` per role; avoid re-login UI in every test.

## Intercept-first / contract tests

**Signals:** heavy `cy.intercept` stubs.

**Action:** `page.route` + fulfill; document which tests are mocked vs real backend.

## Component testing (`cypress/component`)

**Action:** Out of default scope. If requested, map to Playwright component testing (React/Vue/Svelte CT) with a separate folder — do not mix into e2e POM without user OK.

## Plugins

| Plugin | Replacement |
|--------|-------------|
| `@testing-library/cypress` | Playwright getByRole/Label/Text |
| `cypress-xpath` | role/test-id; xpath last |
| `cypress-file-upload` | `setInputFiles` |
| `cypress-real-events` | Playwright real click/hover (usually enough) |
| `cypress-grep` | `--grep` / annotations / projects |
| Allure Cypress | Allure Playwright reporter if required |
| `cypress-mochawesome` | Playwright HTML reporter |

## Parallel / Dashboard

Cypress Dashboard parallelization → Playwright shards (`--shard=x/y`) in CI. No Dashboard feature parity — use traces + HTML report.
