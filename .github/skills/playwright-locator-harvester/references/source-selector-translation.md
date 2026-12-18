# Legacy selectors → harvest strategy

Do **not** paste legacy selectors as final. Translate through the priority ladder.

## Selenium (`By` / PageFactory)

| Source | Harvest approach |
|--------|------------------|
| `By.id("username")` | If id is semantic → `#username` or test-id; else look for label → `getByLabel` |
| `By.name("email")` | `getByLabel` first; else `locator('[name="email"]')` |
| `By.linkText("Login")` | `getByRole('link', { name: 'Login' })` |
| `By.partialLinkText` | `getByRole('link', { name: /.../ })` |
| `By.className("btn-primary")` | Prefer role+name; class only if no a11y name |
| `By.cssSelector` | Re-evaluate; drop deep chains |
| `By.xpath` absolute/indexed | Rebuild with role/testid; keep xpath only as `TODO(locator)` |
| `@FindBy(id = "x")` | Same as `By.id` |

## Selenide

| Source | Harvest approach |
|--------|------------------|
| `$("#id")` | Same as CSS id |
| `$("button", withText("OK"))` | `getByRole('button', { name: 'OK' })` |
| `$$(".row").get(n)` | Prefer row by name; else scoped `nth` + TODO |

## Cypress

| Source | Harvest approach |
|--------|------------------|
| `cy.get('[data-cy=submit]')` | `getByTestId('submit')` + `testIdAttribute: 'data-cy'` |
| `cy.get('[data-testid=x]')` | `getByTestId('x')` |
| `cy.contains('button', 'Save')` | `getByRole('button', { name: 'Save' })` |
| `cy.get('.foo .bar .baz')` | Rebuild; do not keep deep chain |
| `cy.get('tr').eq(2)` | Row by cell text/role; avoid bare eq |
| Custom `data-qa` | Set `testIdAttribute: 'data-qa'` |

## Tosca

| Source | Harvest approach |
|--------|------------------|
| InnerText / label steers | `getByRole` / `getByLabel` / `getByText` |
| Id / Name technical | Same as Selenium id/name |
| ExplicitName | Use for **field naming** in POM, not as selector |
| Absolute XPath from XScan | Re-harvest; never treat as final |
| Table Row/Column | `getByRole('row', { name })` + cell |
| Index / #$ | Fragile — request test-id or unique name |

## Generic HTML clues

| Attribute / clue | Strategy |
|------------------|----------|
| `<label for>` | `getByLabel` |
| `aria-label` / `aria-labelledby` | `getByRole` name |
| `placeholder` only | `getByPlaceholder` |
| `data-testid` / `data-cy` / `data-test` | `getByTestId` |
| `button` / `a` / `input` | matching role |
| Icon-only control | `getByRole(..., { name: aria-label })` or test-id |

## When source is better than nothing

If no DOM evidence exists, emit:

1. Best translation of the source selector
2. `confidence: low`
3. `TODO(locator)` comment
4. Suggested test-id name: `data-testid="<page>-<control>"`
