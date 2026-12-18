# Cypress → Playwright TypeScript mapping

## Navigation & page

| Cypress | Playwright |
|---------|------------|
| `cy.visit(url)` | `await page.goto(url)` |
| `cy.url()` / `cy.title()` | `page.url()` / `await page.title()` |
| `cy.go('back')` | `await page.goBack()` |
| `cy.reload()` | `await page.reload()` |
| `cy.viewport(w, h)` | `await page.setViewportSize({ width, height })` or project `use.viewport` |

## Selectors & queries

| Cypress | Playwright |
|---------|------------|
| `cy.get('selector')` | `page.locator('selector')` |
| `cy.get('[data-cy=submit]')` | `page.getByTestId('submit')` if `testIdAttribute: 'data-cy'` |
| `cy.contains('text')` | `page.getByText('text')` / `getByRole(..., { name })` |
| `cy.get('a').contains('Log')` | `page.getByRole('link', { name: /Log/ })` |
| `cy.get('input').first()` | `locator.first()` / `nth(0)` |
| `cy.get('tr').eq(2)` | `locator.nth(2)` |
| `cy.get('parent').find('child')` | `parent.locator('child')` |
| `cy.root()` | `page.locator(':root')` or scoped locator |
| `cy.xpath(...)` (plugin) | Prefer role/test-id; else `page.locator('xpath=...')` |

Configure in `playwright.config.ts` when keeping `data-cy`:

```typescript
use: { testIdAttribute: 'data-cy' }
```

## Actions

| Cypress | Playwright |
|---------|------------|
| `.click()` | `await locator.click()` |
| `.dblclick()` | `await locator.dblclick()` |
| `.rightclick()` | `await locator.click({ button: 'right' })` |
| `.type('text')` | `await locator.fill('text')` or `pressSequentially` |
| `.clear().type()` | `await locator.fill('text')` |
| `.select('opt')` | `await locator.selectOption('opt')` |
| `.check()` / `.uncheck()` | `await locator.check()` / `uncheck()` |
| `.attachFile` (plugin) | `await locator.setInputFiles(path)` |
| `.trigger('...'`) | `dispatchEvent` / `locator.evaluate` sparingly |
| `.focus()` / `.blur()` | `await locator.focus()` / `blur()` |
| `.scrollIntoView()` | `await locator.scrollIntoViewIfNeeded()` |

## Assertions

| Cypress | Playwright |
|---------|------------|
| `.should('be.visible')` | `await expect(locator).toBeVisible()` |
| `.should('have.text', t)` | `await expect(locator).toHaveText(t)` |
| `.should('contain', t)` | `await expect(locator).toContainText(t)` |
| `.should('have.value', v)` | `await expect(locator).toHaveValue(v)` |
| `.should('have.length', n)` | `await expect(locator).toHaveCount(n)` |
| `.should('have.class', c)` | `await expect(locator).toHaveClass(new RegExp(c))` |
| `.should('be.disabled')` | `await expect(locator).toBeDisabled()` |
| `.should('not.exist')` | `await expect(locator).toHaveCount(0)` |
| `cy.url().should('include', x)` | `await expect(page).toHaveURL(new RegExp(x))` |

## Waits

| Cypress | Playwright |
|---------|------------|
| Auto-retry assertions | `expect` auto-wait |
| `cy.wait(500)` | Remove; wait on condition/response |
| `cy.wait('@alias')` | `waitForResponse` / `waitForRequest` / route |
| `{ timeout: n }` | `{ timeout: n }` on expect/locator actions |

## Aliases & variables

| Cypress | Playwright |
|---------|------------|
| `.as('name')` + `cy.get('@name')` | `const el = page.locator(...)` variable |
| `cy.wrap(value)` | plain TS value |
| `.then(($el) => ...)` | `const text = await locator.innerText()` |

## Network

| Cypress | Playwright |
|---------|------------|
| `cy.intercept(method, url, handler)` | `await page.route(url, handler)` |
| `cy.intercept(...).as('alias')` | keep Request/Response promises or predicate |
| `cy.wait('@alias')` | `const res = await page.waitForResponse(urlOrPred)` |
| Fixture mock body | `route.fulfill({ body, json, path })` |

## Cookies, storage, auth

| Cypress | Playwright |
|---------|------------|
| `cy.setCookie` / `getCookie` | `context.addCookies` / `cookies` |
| `cy.clearCookies` | `context.clearCookies` |
| `cy.clearLocalStorage` | `page.evaluate(() => localStorage.clear())` |
| `cy.session` | `storageState` + `globalSetup` or fixture |
| `Cypress.env('TOKEN')` | `process.env.TOKEN` |

## API

| Cypress | Playwright |
|---------|------------|
| `cy.request('POST', url, body)` | `await request.post(url, { data: body })` |
| `cy.request({ qs, headers })` | `params` / `headers` options |
| Fail on status | Check `response.status()` / `response.ok()` |

## Test structure

| Cypress | Playwright |
|---------|------------|
| `describe` / `context` | `test.describe` |
| `it` / `specify` | `test` |
| `before` / `beforeEach` | `test.beforeAll` / `test.beforeEach` |
| `after` / `afterEach` | `test.afterAll` / `test.afterEach` |
| `it.only` / `it.skip` | `test.only` / `test.skip` |
| Mocha retries config | `retries` in `playwright.config.ts` |
