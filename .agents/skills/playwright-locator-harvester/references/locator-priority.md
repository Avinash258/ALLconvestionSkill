# Locator priority & practices

## Official preference (Playwright)

1. **Role + accessible name** — `getByRole`
2. **Label** — `getByLabel`
3. **Placeholder** — `getByPlaceholder` (fallback for inputs)
4. **Test id** — `getByTestId`
5. **Text** — `getByText` / role name from text
6. **CSS** — resilient attributes only
7. **XPath** — last resort

## Role mapping (common)

| UI control | Role | Example |
|------------|------|---------|
| Button | `button` | `getByRole('button', { name: 'Save' })` |
| Link | `link` | `getByRole('link', { name: 'Register' })` |
| Text input | `textbox` | `getByRole('textbox', { name: 'Email' })` |
| Checkbox | `checkbox` | `getByRole('checkbox', { name: 'Remember me' })` |
| Radio | `radio` | `getByRole('radio', { name: 'UPS' })` |
| Combobox | `combobox` | `getByRole('combobox', { name: 'Country' })` |
| Heading | `heading` | `getByRole('heading', { name: 'Orders', level: 1 })` |
| Dialog | `dialog` | `getByRole('dialog', { name: 'Confirm' })` |
| Table | `table` / `row` / `cell` | compose from row name + cell |
| Navigation | `navigation` | `getByRole('navigation')` |
| Tab | `tab` | `getByRole('tab', { name: 'Details' })` |
| Menu item | `menuitem` | `getByRole('menuitem', { name: 'Logout' })` |

Use `{ exact: true }` when short names collide. Use `name: /Save|Submit/` only when the product intentionally varies copy.

## Scoping

```typescript
const dialog = page.getByRole('dialog', { name: 'Delete user' });
await dialog.getByRole('button', { name: 'Confirm' }).click();
```

```typescript
const row = page.getByRole('row', { name: /Ada Lovelace/ });
await row.getByRole('button', { name: 'Edit' }).click();
```

## Test id configuration

```typescript
// playwright.config.ts
use: {
  testIdAttribute: 'data-testid', // or 'data-cy' | 'data-test' | 'data-qa'
}
```

Then: `page.getByTestId('login-submit')`.

## Stability heuristics

| Prefer | Avoid |
|--------|--------|
| Role + name from label | XPath position |
| `data-testid` on critical controls | CSS module hashes |
| `name` / `aria-label` | Full absolute DOM path |
| Scoped row/dialog locators | Global `nth` without context |
| Regex for minor copy variance | Matching entire paragraph text |

## Confidence rubric

| Level | Criteria |
|-------|----------|
| high | Role/label/test-id verified unique in evidence |
| medium | CSS/`name` attr likely stable; not verified live |
| low | Positional XPath/CSS from legacy only |

Low-confidence locators must include `TODO(locator)` in code comments.
