# Cypress API & hybrid → Playwright TS

## cy.request → API client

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

| Cypress | Playwright |
|---------|------------|
| `cy.request('GET', '/users/1')` | `await usersApi.get('1')` |
| `cy.request({ method, url, body, headers })` | `request.fetch` / verb helpers + options |
| `expect(res.status).to.eq(201)` | `expect(res.status()).toBe(201)` |
| `expect(res.body.name)` | `expect((await res.json()).name)...` |

If API host ≠ UI `baseURL`, extend a custom `apiRequest` fixture with `playwright.request.newContext({ baseURL: process.env.API_BASE_URL })`.

## cy.intercept → route / wait

### Mock

```typescript
await page.route('**/api/users', async (route) => {
  await route.fulfill({
    status: 200,
    contentType: 'application/json',
    body: JSON.stringify([{ id: 1, name: 'Ada' }]),
  });
});
```

### Spy / wait (former `cy.wait('@getUsers')`)

```typescript
const responsePromise = page.waitForResponse('**/api/users');
await page.getByRole('button', { name: 'Refresh' }).click();
const response = await responsePromise;
expect(response.status()).toBe(200);
```

### Modify request

```typescript
await page.route('**/api/**', async (route) => {
  const headers = {
    ...route.request().headers(),
    Authorization: `Bearer ${token}`,
  };
  await route.continue({ headers });
});
```

## Hybrid patterns

### A. API arrange → UI assert

```typescript
test('shows API-created user', async ({ page, usersApi }) => {
  const res = await usersApi.create({ name: 'Ada' });
  const { id } = await res.json();
  await page.goto(`/users/${id}`);
  await expect(page.getByRole('heading', { level: 1 })).toHaveText('Ada');
});
```

### B. UI action → assert network

```typescript
test('save triggers POST', async ({ page }) => {
  await page.goto('/users/new');
  const post = page.waitForRequest(
    (req) => req.method() === 'POST' && req.url().includes('/users'),
  );
  await page.getByRole('button', { name: 'Save' }).click();
  expect((await post).postDataJSON()).toMatchObject({ name: 'Ada' });
});
```

### C. cy.session → storageState

```typescript
// global-setup.ts: UI or API login once → save .auth/user.json
// playwright.config.ts: use: { storageState: '.auth/user.json' }
```

Or a fixture that reuses stored state per worker.

## What not to do

- Do not keep `cy.request` wrappers that shell out to Cypress
- Do not replace every intercept with a fixed timeout
- Do not commit tokens from `cypress.env.json` into the new repo
