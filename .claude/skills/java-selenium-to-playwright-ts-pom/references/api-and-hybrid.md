# API and hybrid conversion (Java → Playwright TS)

## API: RestAssured / HttpClient → Playwright

Wrap each resource in an API client. Tests call clients; avoid inline URL building except one-offs.

### Base client

```typescript
import { APIRequestContext } from '@playwright/test';

export abstract class BaseApiClient {
  constructor(protected readonly api: APIRequestContext) {}
}
```

### Resource client

```typescript
import { APIResponse } from '@playwright/test';
import { BaseApiClient } from './BaseApiClient';

export class UsersApi extends BaseApiClient {
  create(body: unknown): Promise<APIResponse> {
    return this.api.post('/users', { data: body });
  }

  get(id: string): Promise<APIResponse> {
    return this.api.get(`/users/${id}`);
  }
}
```

### Request context setup

Use the built-in `request` fixture, or create a custom fixture with:

- `baseURL` = API base (may differ from UI `baseURL`)
- `extraHTTPHeaders` for auth
- Optional cookies aligned with UI `storageState`

```typescript
// playwright.config.ts or fixture
use: {
  baseURL: process.env.API_BASE_URL,
  extraHTTPHeaders: {
    Authorization: `Bearer ${process.env.API_TOKEN}`,
  },
}
```

If UI and API bases differ, extend a fixture:

```typescript
apiRequest: async ({ playwright }, use) => {
  const ctx = await playwright.request.newContext({
    baseURL: process.env.API_BASE_URL,
    extraHTTPHeaders: {
      Authorization: `Bearer ${process.env.API_TOKEN}`,
    },
  });
  await use(ctx);
  await ctx.dispose();
},
```

### Assert mapping

| RestAssured / Java | Playwright TS |
|--------------------|---------------|
| `statusCode(200)` | `expect(response.status()).toBe(200)` |
| `body("path", equalTo(...))` | `const json = await response.json(); expect(json...).` |
| Header checks | `response.headers()['header-name']` |
| Schema (JSON Schema) | Keep ajv/zod if present; do not invent |

## Hybrid patterns

### A. API arrange → UI assert

1. `usersApi.create(...)` → id  
2. `page.goto(`/users/${id}`)`  
3. `expect` on UI locators  

### B. UI login → API assert

1. Login via `LoginPage` **or** API login writing `storageState`  
2. Call API with same auth  
3. Assert API reflects UI action  

Prefer API login + `storageState` when UI login is only for auth.

### C. Shared storage state

```text
global-setup.ts:
  API or UI login → save .auth/user.json

UI tests:
  use: { storageState: '.auth/user.json' }

API tests:
  request context with same token/cookies
```

### D. Token bridge from UI

```typescript
const token = await page.evaluate(() => localStorage.getItem('access_token'));
// create APIRequestContext with Authorization header
```

## What not to do

- Do not leave RestAssured Java clients as the runtime for the new TS suite
- Do not share one static page across hybrid tests under parallel workers
- Do not call production-destructive APIs without explicit approval and safe env guards
