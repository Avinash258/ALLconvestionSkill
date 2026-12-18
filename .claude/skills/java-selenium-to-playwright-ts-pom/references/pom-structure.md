# Target Playwright TypeScript POM structure

## Project layout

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
    tests/
      ui/
        login.spec.ts
      api/
        users.api.spec.ts
      hybrid/
        create-user-then-verify-ui.spec.ts
    support/
      config/
        settings.ts
      data/
        users.json
      helpers/
        paths.ts
```

## BasePage template

```typescript
import { Page } from '@playwright/test';

export abstract class BasePage {
  constructor(protected readonly page: Page) {}

  async goto(path: string): Promise<void> {
    await this.page.goto(path);
  }
}
```

## Page object template

```typescript
import { Locator, Page } from '@playwright/test';
import { BasePage } from './BasePage';

export class LoginPage extends BasePage {
  private readonly username: Locator;
  private readonly password: Locator;
  private readonly submit: Locator;

  constructor(page: Page) {
    super(page);
    this.username = page.getByLabel('Username');
    this.password = page.getByLabel('Password');
    this.submit = page.getByRole('button', { name: 'Sign in' });
  }

  async loginAs(user: string, password: string): Promise<void> {
    await this.username.fill(user);
    await this.password.fill(password);
    await this.submit.click();
  }
}
```

## Fixtures (inject pages + API)

```typescript
import { test as base, expect, APIRequestContext } from '@playwright/test';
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

## playwright.config.ts essentials

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './src/tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  reporter: [['list'], ['html', { open: 'never' }]],
  use: {
    baseURL: process.env.BASE_URL ?? 'https://example.test',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    ignoreHTTPSErrors: true,
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
});
```

For API-only projects, add a project with `testMatch: /api\\/.*\\.spec\\.ts/` and optional empty browser — or use `request` from the default fixtures.

## package.json scripts

```json
{
  "scripts": {
    "test": "playwright test",
    "test:ui": "playwright test src/tests/ui",
    "test:api": "playwright test src/tests/api",
    "test:hybrid": "playwright test src/tests/hybrid",
    "report": "playwright show-report"
  }
}
```

## Naming

| Java source | TypeScript target |
|-------------|-------------------|
| `LoginPage.java` | `pages/LoginPage.ts` |
| `LoginTests.java` | `tests/ui/login.spec.ts` |
| `UserService.java` (RestAssured) | `api/UsersApi.ts` |
| `DriverFactory` / `BaseTest` | `fixtures/test-fixtures.ts` + config |
| `Hooks.java` (Cucumber) | fixtures or `globalSetup` |
