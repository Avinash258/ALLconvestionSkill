# Target Playwright TypeScript POM (from Cypress)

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
      LoginPage.ts
      HomePage.ts
    components/
      NavBar.ts
    api/
      BaseApiClient.ts
      UsersApi.ts
    flows/
      authenticate.ts          # former cy.login custom command
    tests/
      ui/
        login.spec.ts
      api/
        users.api.spec.ts
      hybrid/
        create-user-ui.spec.ts
    support/
      config/settings.ts
      data/                    # former cypress/fixtures
      helpers/
```

## Page object

```typescript
import { Locator, Page } from '@playwright/test';
import { BasePage } from './BasePage';

export class LoginPage extends BasePage {
  private readonly username: Locator;
  private readonly password: Locator;
  private readonly submit: Locator;

  constructor(page: Page) {
    super(page);
    this.username = page.getByTestId('username');
    this.password = page.getByTestId('password');
    this.submit = page.getByTestId('submit');
  }

  async loginAs(user: string, password: string): Promise<void> {
    await this.username.fill(user);
    await this.password.fill(password);
    await this.submit.click();
  }
}
```

## Fixtures (replace custom commands)

```typescript
import { test as base, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { UsersApi } from '../api/UsersApi';

type Fixtures = {
  loginPage: LoginPage;
  usersApi: UsersApi;
};

export const test = base.extend<Fixtures>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
  usersApi: async ({ request }, use) => {
    await use(new UsersApi(request));
  },
});

export { expect };
```

## Config notes vs Cypress

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './src/tests',
  fullyParallel: true,
  use: {
    baseURL: process.env.BASE_URL ?? 'http://localhost:3000',
    testIdAttribute: 'data-cy', // if Cypress used data-cy
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
});
```

| Cypress `cypress.config` | Playwright |
|--------------------------|------------|
| `e2e.baseUrl` | `use.baseURL` |
| `viewportWidth/Height` | `use.viewport` |
| `defaultCommandTimeout` | `use.actionTimeout` / expect timeout |
| `video` | `use.video` |
| `retries` | `retries` |
| `specPattern` | `testMatch` / `testDir` |

## Naming

| Cypress | Playwright |
|---------|------------|
| `cypress/e2e/login.cy.ts` | `src/tests/ui/login.spec.ts` |
| `cypress/pages/LoginPage.ts` | `src/pages/LoginPage.ts` |
| `cypress/support/commands.ts` | fixtures + `flows/` + page methods |
| `cypress/fixtures/user.json` | `src/support/data/user.json` |
| `cy.request` helpers | `src/api/*Api.ts` |
