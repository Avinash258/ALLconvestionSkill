# Java Selenium → Playwright TypeScript mapping

Prefer Playwright idioms over 1:1 Selenium clones. Selenide one-liners map to locator + expect.

## Navigation & page

| Java Selenium / Selenide | Playwright TS |
|--------------------------|---------------|
| `driver.get(url)` | `await page.goto(url)` |
| `driver.getCurrentUrl()` / `getTitle()` | `page.url()` / `await page.title()` |
| `driver.navigate().refresh()` | `await page.reload()` |
| `driver.navigate().back()` | `await page.goBack()` |
| `driver.close()` / `quit()` | `await context.close()` / `await browser.close()` |
| `open(url)` (Selenide) | `await page.goto(url)` |

## Locators

| Java Selenium / Selenide | Playwright TS |
|--------------------------|---------------|
| `By.id("x")` | `page.locator('#x')` or `getByTestId` |
| `By.cssSelector("a.b")` | `page.locator('a.b')` |
| `By.xpath("//h1")` | `page.locator('xpath=//h1')` — prefer role/text |
| `By.name("email")` | `page.locator('[name="email"]')` |
| `By.className("btn")` | `page.locator('.btn')` |
| `By.linkText("Login")` | `page.getByRole('link', { name: 'Login' })` |
| `By.partialLinkText("Log")` | `page.getByRole('link', { name: /Log/ })` |
| `By.tagName("h1")` | `page.locator('h1')` |
| `@FindBy` / PageFactory | `readonly user = page.getByLabel('Username')` |
| `$("#id")` / `$$(".item")` (Selenide) | `page.locator('#id')` / `page.locator('.item')` |

Preferred order: **getByRole → getByTestId → getByLabel/Text → CSS → XPath**.

## Element actions

| Java Selenium / Selenide | Playwright TS |
|--------------------------|---------------|
| `click()` | `await locator.click()` |
| `sendKeys(text)` | `await locator.fill(text)` (or `pressSequentially`) |
| `clear()` + sendKeys | `fill` replaces content |
| `getText()` / `getAttribute` | `await locator.innerText()` / `getAttribute` |
| `isDisplayed()` / `isEnabled()` | `await locator.isVisible()` / `isEnabled()` |
| `isSelected()` | `await locator.isChecked()` |
| `Select` / `selectOption` | `await locator.selectOption(...)` |
| `Actions.moveToElement` | `await locator.hover()` |
| `Actions.doubleClick` | `await locator.dblclick()` |
| `contextClick` | `await locator.click({ button: 'right' })` |
| `((JavascriptExecutor) driver).executeScript` | `await page.evaluate(...)` sparingly |
| `sendKeys(Keys.ENTER)` | `await locator.press('Enter')` |
| `shouldBe(visible)` (Selenide) | `await expect(locator).toBeVisible()` |

## Waits & asserts

| Java Selenium | Playwright TS |
|---------------|----------------|
| `WebDriverWait` + `ExpectedConditions` | Auto-wait + `expect(locator).toBeVisible()` |
| Implicit wait | Remove |
| `Thread.sleep` | Remove; use `expect` / `waitForURL` / `waitForLoadState` |
| TestNG/JUnit assert on text | `await expect(locator).toHaveText(x)` |
| SoftAssert | Prefer focused expects; or collect errors carefully |

## Frames, windows, dialogs, files

| Java Selenium | Playwright TS |
|---------------|----------------|
| `switchTo().frame` | `page.frameLocator('iframe')` |
| `switchTo().defaultContent` | Use page locators again |
| Window handles | `waitForEvent('popup')`, `context.pages()` |
| `switchTo().alert` | `page.on('dialog', ...)` before the action |
| File input | `await locator.setInputFiles(path)` |
| Download + poll folder | `const [download] = await Promise.all([page.waitForEvent('download'), locator.click()])` |

## Browser options

| Java Selenium | Playwright TS |
|---------------|----------------|
| ChromeOptions args | `launchOptions.args` / project `use` |
| Headless | `use: { headless: true }` |
| Accept insecure certs | `ignoreHTTPSErrors: true` |
| Proxy | `proxy: { server: '...' }` |
| User agent / viewport | `use` in config or context |
| Chrome profile | Prefer `storageState` JSON |

## Auth & state

| Java Selenium | Playwright TS |
|---------------|----------------|
| Add cookies after login | `context.addCookies` or `storageState` |
| Manual token for UI | API login + `storageState` preferred |

## Test lifecycle

| Java Selenium | Playwright TS |
|---------------|----------------|
| New driver per test | New **context** per test (browser reused) |
| Static `WebDriver` singleton | Avoid — breaks parallelism |
| `@AfterMethod quit` | Fixture teardown closes context |
| TestNG parallel=`methods` | Playwright `workers` + isolated storage |
