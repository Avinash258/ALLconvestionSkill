# Target Playwright TypeScript POM (from Tosca)

## Layout

```text
playwright-tests/
  package.json
  playwright.config.ts
  tsconfig.json
  .env.example
  src/
    fixtures/
      test-fixtures.ts
    pages/
      BasePage.ts
      LoginPage.ts          # from Module "Login"
      HomePage.ts
    components/
      MainMenu.ts           # from nested/reusable Module
    api/
      BaseApiClient.ts
      OrdersApi.ts          # from API Engine module
    flows/
      authenticate.ts       # from Reusable TestStepBlock "Login Sequence"
    tests/
      ui/
        login.spec.ts
      api/
        orders.api.spec.ts
      hybrid/
        create-order-ui-verify.spec.ts
    support/
      config/settings.ts
      data/
        login-cases.json    # from TestCaseDesign
      helpers/
        random.ts
```

## Page from Module

```typescript
import { Locator, Page } from '@playwright/test';
import { BasePage } from './BasePage';

/** Tosca Module: Login */
export class LoginPage extends BasePage {
  private readonly username: Locator;
  private readonly password: Locator;
  private readonly submit: Locator;

  constructor(page: Page) {
    super(page);
    // ModuleAttributes → locators (improved from steers when possible)
    this.username = page.getByLabel('Username');
    this.password = page.getByLabel('Password');
    this.submit = page.getByRole('button', { name: 'Sign in' });
  }

  /** Replaces Input steps on Username/Password + Click Sign in */
  async loginAs(user: string, password: string): Promise<void> {
    await this.username.fill(user);
    await this.password.fill(password);
    await this.submit.click();
  }
}
```

## Fixture wiring

```typescript
import { test as base, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { OrdersApi } from '../api/OrdersApi';

type Fixtures = {
  loginPage: LoginPage;
  ordersApi: OrdersApi;
};

export const test = base.extend<Fixtures>({
  loginPage: async ({ page }, use) => use(new LoginPage(page)),
  ordersApi: async ({ request }, use) => use(new OrdersApi(request)),
});

export { expect };
```

## TestCase → spec

```typescript
import { test, expect } from '../../fixtures/test-fixtures';

// Tosca: TestCases/Web/Login/Valid_User_Login
test('Valid_User_Login', async ({ page, loginPage }) => {
  await page.goto('/login');
  await loginPage.loginAs(process.env.USER!, process.env.PASSWORD!);
  await expect(page).toHaveURL(/home/);
});
```

## ExecutionList → config projects (optional)

```typescript
projects: [
  { name: 'smoke', testMatch: /login\.spec\.ts/ },
  { name: 'regression', testDir: './src/tests' },
]
```

Tag converted cases with annotations matching ExecutionList names when helpful:

```typescript
test('Valid_User_Login', { tag: '@smoke' }, async ({ ... }) => { ... });
```
