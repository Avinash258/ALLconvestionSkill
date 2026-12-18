---
name: java-selenium-to-playwright-ts-pom
description: >-
  Convert Java Selenium UI, API, and hybrid test suites of any framework pattern
  (TestNG, JUnit 4/5, Cucumber, Serenity, Selenide, PageFactory, Screenplay)
  into a Playwright TypeScript Page Object Model framework. Use when migrating
  Java Selenium to Playwright TS, rewriting org.openqa.selenium tests, converting
  RestAssured or HttpClient API tests into Playwright APIRequestContext, or
  building a hybrid Playwright POM project from legacy Java automation.
compatibility: Works with Claude Code, GitHub Copilot coding agent, and Agent Skills-compatible tools. Requires Node.js/npm or permission to scaffold a TypeScript Playwright project.
---

# Java Selenium → Playwright TypeScript POM

Migrate Java Selenium (UI / API / hybrid) automation into a **Playwright Test + TypeScript Page Object Model** project. Preserve test intent; modernize structure, waits, and locators.

## When to use

- User asks to convert Java Selenium → Playwright (TypeScript)
- Repo contains `org.openqa.selenium`, WebDriver, PageFactory, Selenide, Serenity, Cucumber + Selenium
- Mixed UI + API (RestAssured / Apache HttpClient / OkHttp) suites need one Playwright TS POM layout
- Any source pattern: classic POM, PageFactory, Screenplay, fluent builders, raw driver calls in tests

## Defaults (override only if user specifies)

| Choice | Default |
|--------|---------|
| Language | TypeScript |
| Runner | `@playwright/test` |
| Pattern | Page Object Model (POM) + fixtures |
| BDD | Cucumber → keep `.feature` only if user requires; else map scenarios to `test.describe` / `test` |
| API tests | `request` fixture / `APIRequestContext` |
| Package manager | Match repo (`npm` / `pnpm` / `yarn`); else **npm** |
| Parallelism | Playwright projects + workers; isolated browser contexts |

## Progress checklist

Copy and update as you work:

```
Conversion Progress:
- [ ] 1. Inventory source suite
- [ ] 2. Scaffold Playwright TS POM target
- [ ] 3. Map shared infrastructure
- [ ] 4. Convert pages / components (via playwright-locator-harvester)
- [ ] 5. Convert UI tests
- [ ] 6. Convert API tests
- [ ] 7. Convert hybrid flows
- [ ] 8. Port data, config, hooks
- [ ] 9. Build + smoke validate
- [ ] 10. Report gaps / manual follow-ups
```

## Workflow

### 1. Inventory source suite

Scan for:

- Runner / BDD: TestNG, JUnit 4/5, Cucumber, Serenity BDD, Spock
- Driver factory / BaseTest / `@Before` / `@BeforeMethod` hooks
- Page/component classes vs logic embedded in tests
- Locators: `By.*`, `@FindBy`, Selenide `$`, Serenity targets
- Waits: `WebDriverWait`, `Thread.sleep`, implicit waits, Selenide timeouts
- API clients: RestAssured, HttpClient, OkHttp, Feign
- Hybrid patterns: API setup → UI assert, or UI login → API call
- Config: `testng.xml`, `junit-platform`, `application.properties`, env, Excel/JSON/CSV
- Reporting: Allure, Extent, Cucumber reports, screenshots

Produce a short inventory table (framework, #UI, #API, #hybrid, shared bases).

Read [references/framework-patterns.md](references/framework-patterns.md) for pattern-specific handling.

### 2. Scaffold Playwright TS POM target

Create (or align to) this layout — see [references/pom-structure.md](references/pom-structure.md):

```text
playwright-tests/
  package.json
  playwright.config.ts
  tsconfig.json
  src/
    fixtures/
      test-fixtures.ts       # extend test with pages + api
    pages/
      BasePage.ts
      <Feature>Page.ts
    components/              # optional widgets
    api/
      BaseApiClient.ts
      <Resource>Api.ts
    tests/
      ui/
      api/
      hybrid/
    support/
      config/
      data/
      helpers/
  features/ + steps/         # only if keeping Cucumber
```

Init if missing:

```bash
npm init playwright@latest
# or: npm i -D @playwright/test typescript && npx playwright install
```

### 3. Map shared infrastructure

| Java Selenium concept | Playwright TS target |
|-----------------------|----------------------|
| `WebDriver` / DriverFactory | `browser` + `context` + `page` via fixtures |
| `@BeforeClass` / One-time setup | `globalSetup` or worker-scoped fixture |
| `@BeforeMethod` new driver | New **context** (or page) per test |
| Implicit / explicit wait | Auto-wait + `expect(locator)` |
| `Thread.sleep` | Remove; use expect / `waitForURL` |
| `Actions` / JS click | `locator` methods; `page.evaluate` sparingly |
| Window/tab handles | `page` / `context.pages()` / `waitForEvent('popup')` |
| Frames | `frameLocator` |
| Alerts | `page.on('dialog')` |
| Downloads | `waitForEvent('download')` |
| Cookies / storage | `context.addCookies` / `storageState` |
| Screenshots | `page.screenshot`; trace on failure in config |
| RestAssured / HttpClient | `APIRequestContext` in `api/` clients |

Full API map: [references/selenium-playwright-mapping.md](references/selenium-playwright-mapping.md).

### 4. Convert pages / components (POM rules)

**Locators:** load and follow skill `playwright-locator-harvester` for every control. Do not 1:1 copy `By`/`@FindBy`/Selenide `$` when a higher-priority Playwright locator exists. Include a harvest table in the conversion summary.

- One page class per UI surface; constructor takes `Page`
- Locators as **readonly** fields (or private getters) — do not expose raw selector strings as the public API
- Public methods = user actions / queries (`loginAs`, `getErrorMessage`)
- Prefer assertions in tests via `expect`; avoid asserts in pages unless the source POM already did
- Replace `@FindBy` / PageFactory with **harvested** Playwright locators
- Nested widgets → `components/`
- Low-confidence only: keep legacy selector with `// TODO(locator)`

### 5. Convert UI tests

- Tests orchestrate pages + data; no raw selectors in test bodies
- Replace TestNG/JUnit asserts on driver state with `await expect(locator).toBeVisible()` etc.
- Keep test names and groups/tags when possible (`@Tag` / TestNG groups → Playwright annotations / grep)
- Drop `Thread.sleep`
- Parallel: isolate context; no static shared `Page`

### 6. Convert API tests

- Wrap endpoints in `api/*Client` using `APIRequestContext`
- Map status/body/header asserts to Playwright response helpers
- Auth: storage state or default headers on the request context
- Details: [references/api-and-hybrid.md](references/api-and-hybrid.md)

### 7. Convert hybrid flows

1. **API arrange → UI assert** — API fixture creates data; UI opens page
2. **UI login → API assert** — save `storageState`, or extract token; call API client
3. **Shared auth** — fixtures share `baseURL` / config and optional `storageState` file

Do not keep Java Selenium WebDriver alongside Playwright in the same converted suite.

### 8. Port data, config, hooks

- Move URLs/credentials to env + `playwright.config.ts` / `.env` (never hardcode secrets)
- Rebind Cucumber hooks to Playwright fixtures if keeping BDD
- Convert custom waits only if still needed under auto-wait
- Enable screenshot/video/trace in `playwright.config.ts`

### 9. Validate

1. `npx tsc --noEmit` (if configured) + `npx playwright test` smoke subset
2. Run 1 login UI, 1 API, 1 hybrid
3. Fix locator/wait failures; strengthen locators before raising timeouts
4. Note out-of-scope items (Appium, WinAppDriver, pure TestNG XML suite runners — map manually)

### 10. Deliverable summary

Report inventory vs converted counts, target path, smoke commands, and remaining manual items.

## Conversion rules (non-negotiable)

1. **Preserve behavior** — same scenarios and assertion meaning
2. **POM always** — no selector soup in tests
3. **No Java Selenium leftovers** in the TS project (`org.openqa.selenium` stays in source-only archive if kept)
4. **No sleep-based sync**
5. **One browser context per test** (default)
6. **Do not invent coverage** — convert existing cases; flag gaps
7. **Secrets stay out of source** — env / CI variables

## Out of scope (unless user expands)

- Keeping Java as the Playwright language (this skill targets **TypeScript**)
- Appium / mobile / desktop
- Rewriting the application under test
- Full redesign of business test cases

## Additional resources

- **Shared locator harvest (required for UI):** skill `playwright-locator-harvester`
- Locator & API mapping: [references/selenium-playwright-mapping.md](references/selenium-playwright-mapping.md)
- Target POM layout & templates: [references/pom-structure.md](references/pom-structure.md)
- API + hybrid guidance: [references/api-and-hybrid.md](references/api-and-hybrid.md)
- Source framework patterns: [references/framework-patterns.md](references/framework-patterns.md)
- Before/after samples: [examples.md](examples.md)
