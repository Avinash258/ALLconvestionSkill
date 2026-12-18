# Harvest output templates

## TypeScript page fields

```typescript
import { Locator, Page } from '@playwright/test';

export class CheckoutPage {
  private readonly email: Locator;
  private readonly payNow: Locator;
  private readonly error: Locator;

  constructor(private readonly page: Page) {
    this.email = page.getByLabel('Email');
    this.payNow = page.getByRole('button', { name: 'Pay now' });
    this.error = page.getByRole('alert');
  }
}
```

## Harvest table (required in conversion summary)

```markdown
| Control | Source | Strategy | Playwright locator | Confidence |
|---------|--------|----------|--------------------|------------|
| email | By.id("email") | label | getByLabel('Email') | high |
| payNow | //button[3] | role | getByRole('button', { name: 'Pay now' }) | high |
| rows | cy.get('tr') | role+name | getByRole('row', { name: /Ada/ }) | medium |
```

## JSON (optional machine-readable)

```json
{
  "page": "CheckoutPage",
  "testIdAttribute": "data-testid",
  "locators": [
    {
      "name": "email",
      "strategy": "label",
      "code": "page.getByLabel('Email')",
      "confidence": "high",
      "source": "By.id(\"email\")"
    }
  ]
}
```

## Scoped / table pattern

```typescript
rowByName(name: string | RegExp): Locator {
  return this.page.getByRole('row', { name });
}

async editUser(name: string | RegExp): Promise<void> {
  await this.rowByName(name).getByRole('button', { name: 'Edit' }).click();
}
```

## Low-confidence placeholder

```typescript
// TODO(locator): low confidence — harvested from absolute XPath only; add data-testid="order-submit"
this.submit = page.locator('xpath=//*[@id="root"]/div[2]/button[1]');
```
