# API and hybrid (C# → Playwright TS)

## RestSharp / HttpClient → Playwright

```typescript
import { APIRequestContext, APIResponse } from '@playwright/test';

export class UsersApi {
  constructor(private readonly api: APIRequestContext) {}

  create(body: unknown): Promise<APIResponse> {
    return this.api.post('/users', { data: body });
  }

  get(id: string): Promise<APIResponse> {
    return this.api.get(`/users/${id}`);
  }
}
```

| C# / RestSharp | Playwright TS |
|----------------|---------------|
| `client.Execute(request)` status | `expect(response.status()).toBe(201)` |
| Deserialize body | `await response.json()` |
| Auth header | `extraHTTPHeaders` on request context |

If API host ≠ UI `baseURL`, extend a custom `apiRequest` fixture with `playwright.request.newContext({ baseURL: process.env.API_BASE_URL })`.

## Hybrid

### API arrange → UI assert

```typescript
const res = await usersApi.create({ name: 'Ada' });
const { id } = await res.json();
await page.goto(`/users/${id}`);
await expect(page.getByRole('heading', { level: 1 })).toHaveText('Ada');
```

### UI login → API

Prefer API login + `storageState`. Or bridge token from `page.evaluate(() => localStorage.getItem('access_token'))`.

## What not to do

- Do not leave RestSharp as the runtime for the new TS suite
- Do not keep OpenQA.Selenium in the Playwright project
