# Target best-practice Playwright TS POM

```text
playwright/   # or repo root if already playwright-only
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
      ...
    components/          # optional reusable widgets
    api/
      BaseApiClient.ts
      ...
    flows/               # optional multi-page business sequences
    tests/
      ui/
      api/
      hybrid/
    support/
      config/
      data/
      helpers/
  global-setup.ts        # optional storageState
  .auth/                 # gitignored storage state
```

## Fixture pattern

```typescript
import { test as base, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

type Fixtures = {
  loginPage: LoginPage;
};

export const test = base.extend<Fixtures>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
});

export { expect };
```

Specs import `{ test, expect }` from fixtures, not from `@playwright/test` directly (except config/global-setup).

## Config essentials

```typescript
export default defineConfig({
  testDir: './src/tests',
  fullyParallel: true,
  use: {
    baseURL: process.env.BASE_URL,
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    testIdAttribute: 'data-testid',
  },
});
```

## Naming

| Before (unstructured) | After |
|-----------------------|--------|
| `tests/login.spec.ts` with inline locators | `pages/LoginPage.ts` + `tests/ui/login.spec.ts` |
| `helpers/api.ts` grab bag | `api/UsersApi.ts` |
| `utils/login.js` | `flows/authenticate.ts` or storageState |
