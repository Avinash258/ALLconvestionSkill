# Source Java framework patterns → conversion tactics

Detect the dominant pattern first; do not force styles beyond POM unless requested.

## Classic POM (manual By locators)

**Signals:** `*Page` classes take `WebDriver`; tests call page methods.

**Action:** Map to `*Page` with `Page`; replace `By` with Playwright locators.

## PageFactory / @FindBy

**Signals:** `@FindBy`, `PageFactory.initElements`.

**Action:** Remove PageFactory. Declare `Locator` fields in the constructor. Keep public methods.

## Selenide

**Signals:** `com.codeborne.selenide`, `$`, `$$`, `open`, `shouldBe`.

**Action:** Map `$` → `page.locator` / getBy*; `shouldBe` → `expect`. Drop Selenide config; use Playwright timeouts.

## Fat tests / no POM

**Signals:** selectors and flows live in test methods.

**Action:** Extract pages while converting. Do not copy selector soup into `.spec.ts` files.

## Screenplay (Serenity / custom)

**Signals:** Actors, Tasks, Questions, Abilities.

**Action:** Default collapse into POM + specs unless user asks to keep Screenplay. Tasks → page methods; Questions → expect helpers.

## Fluent / builder DSL

**Signals:** `login.withUser(x).withPassword(y).submit()`.

**Action:** Keep fluent public API on page objects if thin; implement with Playwright underneath.

## TestNG

**Signals:** `testng.xml`, `@Test(groups=...)`, `@DataProvider`, `@BeforeMethod`.

**Action:**

- Groups → Playwright `tag` / grep / project `testMatch`
- DataProvider → `for (... of data)` or `test.each` / parameterized loops
- suite XML parallel → Playwright `workers` + isolated context

## JUnit 4 / 5

**Signals:** `@Test`, `@BeforeEach`, `@Tag`, `@ParameterizedTest`.

**Action:** Map to `test` / `test.beforeEach` / annotations; parameterized → `for` or `test.extend` data tables.

## Cucumber JVM

**Signals:** `*.feature`, `@Given`, `picocontainer` / Spring DI for driver.

**Action:**

1. Default: convert scenarios to `test.describe` + `test` (clearer with `@playwright/test`)
2. If user requires Gherkin: keep features and use a maintained Cucumber+Playwright TS bridge; rebind steps to page objects
3. Replace driver hooks with fixtures

## Serenity BDD

**Signals:** `@Steps`, `Serenity. wheres`, Screenplay libraries.

**Action:** Extract step methods into page/API clients; drop Serenity runtime unless user mandates a Serenity-JS target (out of default scope — flag and ask).

## RestAssured-only or hybrid modules

**Action:** `api/` clients + `tests/api` / `tests/hybrid`. Remove dual-stack after migration.

## Static WebDriver singleton

**Signals:** `public static WebDriver driver`.

**Action:** Eliminate. Use fixtures. Call out parallel readiness in the summary.

## Selenium Grid / RemoteWebDriver

**Action:** Map to `connect` options only if remote grid is still required. Else local browsers + CI containers (`npx playwright install`).

## Custom wait utilities

**Action:** Delete when auto-wait + `expect` cover them. Keep domain polling only for non-UI side effects.
