# Tosca ActionModes & steers → Playwright

## ActionMode mapping

| ActionMode | Typical Playwright |
|------------|-------------------|
| Input | `await locator.fill(value)` |
| Input (dropdown) | `await locator.selectOption(value)` |
| Input (checkbox/radio) | `await locator.check()` / `setChecked(true)` |
| Input (file) | `await locator.setInputFiles(path)` |
| Select / Click | `await locator.click()` |
| Verify | `await expect(locator).toHaveText(v)` / `toBeVisible()` / `toHaveValue(v)` / `toBeChecked()` |
| Verify (table cell) | locate cell → `toHaveText` |
| Buffer | `const x = await locator.innerText()` (or `inputValue`) |
| WaitOn | `await expect(locator).toBeVisible({ timeout })` |
| WaitOn (URL/title) | `await page.waitForURL` / `expect(page).toHaveTitle` |
| Clear / empty Input | `await locator.clear()` or `fill('')` |
| Exists / NotExists | `toBeVisible` / `toHaveCount(0)` / `not.toBeVisible` |
| Drag / Drop | `locator.dragTo` |
| Hover | `locator.hover` |

## Steering / identification → locators

Tosca steers vary by engine. Prefer improving locators:

| Tosca-style identity | Prefer in Playwright |
|----------------------|----------------------|
| InnerText / label | `getByLabel` / `getByText` / `getByRole` |
| Id | `#id` or `getByTestId` if id is stable test id |
| Name | `[name="..."]` |
| XPath / Absolute path | Last resort; rewrite to role/test-id |
| ExplicitName | Use as page method / locator name, not selector |
| Index / #$ | `nth(i)` — fragile; add test-id when possible |
| Ancestor Module context | Scope with `page.locator(parent).getByRole(...)` |

If only XScan XPath is available, keep it temporarily as:

```typescript
this.submit = page.locator('xpath=...'); // TODO(selector): replace with role/test-id
```

## Control types (common web)

| Tosca control | Playwright |
|---------------|------------|
| TextBox | `getByLabel` / `locator('input')` + `fill` |
| Button | `getByRole('button', { name })` + `click` |
| Link | `getByRole('link', { name })` |
| ComboBox | `selectOption` or listbox pattern |
| CheckBox | `getByRole('checkbox')` + `setChecked` |
| RadioButton | `getByRole('radio', { name })` |
| Table | `getByRole('table')` + row/cell locators |
| Image / Icon button | `getByRole('button', { name })` or test-id |
| Container / Generic | parent `locator` for scoping |

## Tables

Tosca table ModuleAttributes (Row/Column) →:

```typescript
const cell = page.getByRole('row', { name: /Ada/ }).getByRole('cell').nth(2);
await expect(cell).toHaveText('Active');
```

Or encapsulate as `usersTable.cell(rowKey, columnName)`.

## Synchronization

| Tosca | Playwright |
|-------|------------|
| Default sync / WaitOn | Auto-wait + `expect` |
| Fixed wait (ms) in TestCase | Remove; replace with condition expect |
| Exists before Input | Usually unnecessary; click/fill auto-wait |

## Expressions & dynamic values

| Tosca | Playwright |
|-------|------------|
| `{B[BufferName]}` | TS variable from earlier step |
| `{DATE}` / `{RANDOM}` | helpers in `support/helpers/` |
| `{XL[...]}` / TCD path | data file field |
| `{CP[Param]}` | `process.env.PARAM` / settings module |

Do not implement a full Tosca expression engine; translate each used expression to clear TS.
