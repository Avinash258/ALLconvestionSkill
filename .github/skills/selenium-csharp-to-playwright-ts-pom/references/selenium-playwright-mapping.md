# C# Selenium → Playwright TypeScript mapping

Prefer Playwright idioms over 1:1 Selenium clones.

## Navigation & page

| C# Selenium | Playwright TS |
|-------------|---------------|
| `driver.Navigate().GoToUrl(url)` | `await page.goto(url)` |
| `driver.Url` / `Title` | `page.url()` / `await page.title()` |
| `driver.Navigate().Refresh()` | `await page.reload()` |
| `driver.Navigate().Back()` | `await page.goBack()` |
| `driver.Close()` / `Quit()` | `await context.close()` / `await browser.close()` |

## Locators

| C# Selenium | Playwright TS |
|-------------|----------------|
| `By.Id("x")` | `page.locator('#x')` or `getByTestId` |
| `By.CssSelector("a.b")` | `page.locator('a.b')` |
| `By.XPath("//h1")` | Prefer role/text; else `page.locator('xpath=//h1')` |
| `By.Name("email")` | `page.locator('[name="email"]')` |
| `By.ClassName("btn")` | `page.locator('.btn')` |
| `By.LinkText("Login")` | `page.getByRole('link', { name: 'Login' })` |
| `By.PartialLinkText("Log")` | `page.getByRole('link', { name: /Log/ })` |
| `By.TagName("h1")` | `page.locator('h1')` |
| `FindsBy` / PageFactory | `readonly user = page.getByLabel('Username')` |

Use skill `playwright-locator-harvester` — do not paste brittle By.xpath as final.

## Element actions

| C# Selenium | Playwright TS |
|-------------|----------------|
| `Click()` | `await locator.click()` |
| `SendKeys(text)` | `await locator.fill(text)` |
| `Clear()` + SendKeys | `fill` replaces content |
| `Text` / `GetAttribute` | `innerText()` / `getAttribute` |
| `Displayed` / `Enabled` | `isVisible()` / `isEnabled()` |
| `Selected` | `isChecked()` |
| `SelectElement` | `selectOption(...)` |
| `Actions.MoveToElement` | `hover()` |
| `Actions.DoubleClick` | `dblclick()` |
| `ContextClick` | `click({ button: 'right' })` |
| `IJavaScriptExecutor` | `page.evaluate(...)` sparingly |
| `SendKeys(Keys.Enter)` | `press('Enter')` |

## Waits & asserts

| C# Selenium | Playwright TS |
|-------------|----------------|
| `WebDriverWait` + ExpectedConditions | Auto-wait + `expect(locator).toBeVisible()` |
| Implicit wait | Remove |
| `Thread.Sleep` | Remove |
| NUnit `Assert.That(el.Text, ...)` | `await expect(locator).toHaveText(...)` |

## Frames, windows, dialogs, files

| C# Selenium | Playwright TS |
|-------------|----------------|
| `SwitchTo().Frame` | `page.frameLocator(...)` |
| Window handles | `waitForEvent('popup')`, `context.pages()` |
| `SwitchTo().Alert` | `page.on('dialog', ...)` |
| File input | `setInputFiles(path)` |
| Download | `waitForEvent('download')` |

## Auth & API

| C# Selenium / RestSharp | Playwright TS |
|-------------------------|---------------|
| Cookie after login | `storageState` / `addCookies` |
| RestSharp / HttpClient | `APIRequestContext` / `request` fixture |
