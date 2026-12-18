# Source framework patterns → conversion tactics

Detect the dominant pattern first; do not force a rewrite style the repo never used beyond POM.

## Classic POM (manual locators)

**Signals:** `*Page` classes take `IWebDriver`; tests call page methods.

**Action:** Map each page to Playwright TS `*Page` with `Page`; move `By` fields to harvested `Locator`s.

## PageFactory / FindsBy

**Signals:** `[FindsBy]`, `PageFactory.InitElements`.

**Action:** Delete PageFactory init. Declare `Locator` fields in the TS constructor. Same public method intent (async).

## Fat tests / no POM

**Signals:** selectors and flows live in test methods.

**Action:** Extract pages while converting. Do not copy selector soup into Playwright tests.

## Screenplay / Journey / Task pattern

**Signals:** Actors, Tasks, Questions, Abilities.

**Action:** Default collapse into POM + test methods unless user asks to keep Screenplay. Map Tasks → page methods; Questions → expect helpers.

## Fluent / builder DSL

**Signals:** `Login.WithUser(x).WithPassword(y).Submit()`.

**Action:** Keep fluent public API on page objects if thin; implement with Playwright underneath.

## SpecFlow / Reqnroll (BDD)

**Signals:** `*.feature`, `[Binding]`, `BeforeScenario` starts driver.

**Action:**

1. Keep feature files unless user wants plain NUnit
2. Rebind step definitions to Playwright pages
3. Replace Selenium hooks with Playwright fixture / `IObjectContainer` registration of `IPage`
4. ScenarioContext driver keys → inject pages or `IPage`

## NUnit / xUnit / MSTest only

**Action:** Map to `@playwright/test`. Preserve categories as tags/annotations / grep.

## Keyword / data-driven Excel engines

**Signals:** Excel sheets drive keyword steps.

**Action:** Convert keywords that map to UI/API into page/API methods; keep data files if still useful (CSV/JSON preferred over Excel when easy). Flag unsupported keywords.

## Hybrid Selenium UI + RestSharp API

**Action:** Split into `Pages/` + `Api/` + `Tests/Hybrid/`. Remove dual-stack after migration.

## Parallel BaseTest with static driver

**Signals:** `public static IWebDriver Driver`.

**Action:** Eliminate static driver. Use context-per-test. Call out parallel enablement in summary.

## Selenium Grid / RemoteWebDriver

**Action:** Map to Playwright `BrowserType.ConnectAsync` / `ConnectOptions` only if user still needs remote grid. Otherwise local browsers + CI containers.

## Custom wait utilities

**Action:** Delete if Playwright auto-wait + `Expect` cover them. Keep domain-specific polling only when checking non-UI side effects.
