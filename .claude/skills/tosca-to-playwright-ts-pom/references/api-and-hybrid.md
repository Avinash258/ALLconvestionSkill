# Tosca API Engine & hybrid → Playwright TS

## API Module → client

Tosca API request/verify steps become methods on typed clients.

```typescript
import { APIRequestContext, APIResponse } from '@playwright/test';

export class OrdersApi {
  constructor(private readonly api: APIRequestContext) {}

  create(body: unknown): Promise<APIResponse> {
    return this.api.post('/orders', { data: body });
  }

  get(id: string): Promise<APIResponse> {
    return this.api.get(`/orders/${id}`);
  }
}
```

### Request / verify mapping

| Tosca API | Playwright |
|-----------|------------|
| Method + Resource / URL | `api.get/post/put/patch/delete` |
| Request body | `{ data: body }` |
| Headers | `extraHTTPHeaders` on context or per-call `headers` |
| Verify status | `expect(response.status()).toBe(code)` |
| Verify JSON path | `const j = await response.json(); expect(j...).` |
| Buffer response field | `const id = (await response.json()).id` |
| Auth (basic/OAuth/API key) | headers / `storageState` / token fixture |

Use a dedicated request context when API `baseURL` differs from UI:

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

## Hybrid patterns (common in Tosca)

### A. API create → UI verify

Tosca: API Engine TestSteps then UI Module Verify  

```typescript
test('create order via API then see in UI', async ({ page, ordersApi }) => {
  const res = await ordersApi.create({ item: 'Widget' });
  expect(res.status()).toBe(201);
  const { id } = await res.json();
  await page.goto(`/orders/${id}`);
  await expect(page.getByRole('heading', { level: 1 })).toHaveText(/Widget/);
});
```

### B. UI login → buffer → API

Tosca: UI login, Buffer token, API uses `{B[token]}`  

Prefer API login + `storageState`, or:

```typescript
const token = await page.evaluate(() => localStorage.getItem('access_token'));
// newContext with Authorization header for subsequent API calls
```

### C. Shared TCPs for UI + API

Map Tosca configuration parameters:

| TCP | Env / config |
|-----|----------------|
| `UI.BaseUrl` | `BASE_URL` |
| `API.BaseUrl` | `API_BASE_URL` |
| `API.Token` | `API_TOKEN` |

## Data (TCD / buffers)

- Export TestCaseDesign instances to `support/data/*.json`
- Drive with `for (const row of data)` or duplicate `test()` names with suffixes
- Dynamic buffers mid-flow stay as local `const` in the spec or flow helper

## What not to do

- Do not require Tosca API Scan or TC-Shell to execute the new suite
- Do not leave passwords from Tosca TCD in JSON committed to git
- Do not call destructive production APIs without explicit approval
