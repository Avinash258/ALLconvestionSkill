---
name: selenium-csharp-to-playwright-ts-pom
description: >-
  Convert C# Selenium UI, API, and hybrid test suites of any framework pattern
  (NUnit, xUnit, MSTest, SpecFlow/Reqnroll, PageFactory, Screenplay, custom POM)
  into a Playwright TypeScript Page Object Model framework. Use when migrating
  C# Selenium to Playwright TS, rewriting OpenQA.Selenium tests, converting
  RestSharp or HttpClient API tests into Playwright APIRequestContext, or
  building a hybrid Playwright POM project from legacy C# automation.
compatibility: Works with Claude Code, GitHub Copilot coding agent, and Agent Skills-compatible tools. Requires Node.js/npm or permission to scaffold a TypeScript Playwright project.
---

# C# Selenium → Playwright TypeScript POM

Migrate **C# Selenium** (UI / API / hybrid) automation into a **Playwright Test + TypeScript Page Object Model** project. Preserve test intent; modernize structure, waits, and locators. **Target language is TypeScript only** (not Microsoft.Playwright C#).

## When to use

- User asks to convert C# Selenium → Playwright (TypeScript)
- Repo contains `OpenQA.Selenium`, WebDriver, PageFactory, SpecFlow + Selenium
- Mixed UI + API (RestSharp / HttpClient) suites need one Playwright **TS** POM layout
- Any source pattern: classic POM, PageFactory, Screenplay, fluent builders, raw driver calls in tests

## Defaults (override only if user specifies)

| Choice | Default |
|--------|---------|
| Language | **TypeScript** |
| Runner | `@playwright/test` |
| Pattern | Page Object Model (POM) + fixtures |
| BDD | SpecFlow/Reqnroll → map scenarios to `test.describe` / `test` unless user requires Gherkin |
| API tests | `request` fixture / `APIRequestContext` |
| Package manager | Match repo; else **npm** |
| Parallelism | Playwright workers + isolated browser contexts |

## Progress checklist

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

- Test runner and BDD (NUnit/xUnit/MSTest/SpecFlow)
- Driver factory / BaseTest / hooks
- Page/component classes vs logic embedded in tests
- Locators: `By.*`, XPath, CSS, link text, `FindsBy`
- Waits: `WebDriverWait`, `Thread.Sleep`, implicit waits
- API clients: RestSharp, `HttpClient`, Flurl
- Hybrid patterns: API setup → UI assert, or UI login → API call
- Config: `appsettings`, `.runsettings`, env vars, Excel/JSON/CSV data
- Reporting: Allure, Extent, SpecFlow reports, screenshots/video

Produce a short inventory table (framework, #UI, #API, #hybrid, shared bases).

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

Do **not** scaffold a .NET Playwright project unless the user explicitly overrides the TypeScript default.

### 3. Map shared infrastructure

| C# Selenium | Playwright TypeScript |
|-------------|------------------------|
| `IWebDriver` / DriverFactory | `browser` + `context` + `page` via fixtures |
| `[OneTimeSetUp]` / ClassInit | `globalSetup` or worker-scoped fixture |
| `[SetUp]` new driver | New **context** (or page) per test |
| Implicit / explicit wait | Auto-wait + `expect(locator)` |
| `Thread.Sleep` | Remove; use expect / `waitForURL` |
| `Actions` / JS click | `locator` methods; `page.evaluate` sparingly |
| Window/tab handles | `waitForEvent('popup')`, `context.pages()` |
| Frames | `frameLocator` |
| Alerts | `page.on('dialog')` |
| Downloads | `waitForEvent('download')` |
| Cookies / storage | `context.addCookies` / `storageState` |
| Screenshots | `page.screenshot`; trace on failure in config |
| RestSharp / HttpClient | `APIRequestContext` in `api/` clients |

Full map: [references/selenium-playwright-mapping.md](references/selenium-playwright-mapping.md).

### 4. Convert pages / components (POM rules)

**Locators:** load skill `playwright-locator-harvester` for every control. Include a harvest table in the summary.

- One page class per UI surface; constructor takes `Page`
- Locators as **readonly** fields; public async methods = actions/queries
- Prefer assertions in specs via `expect`
- Replace PageFactory `[FindsBy]` with harvested Playwright **TS** locators
- Nested widgets → `components/`
- Low-confidence only: legacy selector + `TODO(locator)`

### 5. Convert UI tests

- `describe`/`[Test]` → `test.describe` / `test`
- Async/await everywhere; no Selenium command style
- Keep names and categories → annotations / grep tags when possible
- Drop `Thread.Sleep`
- Parallel: isolated context; no static shared page

### 6. Convert API tests

- RestSharp/`HttpClient` → `api/*Api.ts` + `APIRequestContext`
- Details: [references/api-and-hybrid.md](references/api-and-hybrid.md)

### 7. Convert hybrid flows

1. API arrange → UI assert  
2. UI login → API assert (`storageState` preferred for auth)  
3. Shared config for UI + API base URLs  

Do not keep C# Selenium WebDriver in the new TS suite.

### 8. Port data, config, hooks

- `appsettings` / runsettings → `playwright.config.ts` + `.env`
- SpecFlow hooks → fixtures / `globalSetup`
- Secrets → env / CI only

### 9. Validate

1. `npx tsc --noEmit` (if configured) + `npx playwright test` smoke (1 UI, 1 API, 1 hybrid)
2. Strengthen locators before raising timeouts
3. Flag Appium / WinAppDriver as out of scope

### 10. Deliverable summary

Inventory vs converted counts, target path, smoke commands, remaining manual items.

## Conversion rules (non-negotiable)

1. **Preserve behavior**
2. **POM always** — thin specs
3. **Target is TypeScript** — no C# Playwright output by default
4. **No Selenium leftovers** in the TS project
5. **No sleep-based sync**
6. **One browser context per test** (default)
7. **Do not invent coverage**
8. **Secrets out of source**
9. **Use `playwright-locator-harvester`** for UI locators

## Out of scope (unless user expands)

- Keeping Microsoft.Playwright **C#** as the target (this skill is **TypeScript** only)
- Java/Python Selenium sources (use other skills)
- Appium / mobile / desktop
- Rewriting the application under test

## Additional resources

- **Shared locator harvest (required):** skill `playwright-locator-harvester`
- Mapping: [references/selenium-playwright-mapping.md](references/selenium-playwright-mapping.md)
- POM layout: [references/pom-structure.md](references/pom-structure.md)
- API + hybrid: [references/api-and-hybrid.md](references/api-and-hybrid.md)
- Framework patterns: [references/framework-patterns.md](references/framework-patterns.md)
- Examples: [examples.md](examples.md)
