# Cypress → Playwright TS examples

## UI page + spec

### Before (Cypress)

```typescript
// cypress/e2e/login.cy.ts
it('valid user can login', () => {
  cy.visit('/login');
  cy.get('[data-cy=username]').type('demo');
  cy.get('[data-cy=password]').type('pass');
  cy.get('[data-cy=submit]').click();
  cy.url().should('include', '/home');
});
```

### After (Playwright POM)

```typescript
// pages/LoginPage.ts
async loginAs(user: string, password: string) {
  await this.username.fill(user);
  await this.password.fill(password);
  await this.submit.click();
}

// tests/ui/login.spec.ts
test('valid user can login', async ({ page, loginPage }) => {
  await page.goto('/login');
  await loginPage.loginAs('demo', 'pass');
  await expect(page).toHaveURL(/.*\/home/);
});
```

## Custom command → fixture / flow

### Before

```typescript
Cypress.Commands.add('login', (user, password) => {
  cy.request('POST', '/api/login', { user, password }).then((resp) => {
    window.localStorage.setItem('token', resp.body.token);
  });
});

it('shows dashboard', () => {
  cy.login('demo', 'pass');
  cy.visit('/dashboard');
  cy.contains('Dashboard').should('be.visible');
});
```

### After

```typescript
// Prefer storageState from global-setup, or:
test('shows dashboard', async ({ page, request }) => {
  const res = await request.post('/api/login', {
    data: { user: 'demo', password: 'pass' },
  });
  const { token } = await res.json();
  await page.goto('/dashboard');
  await page.evaluate((t) => localStorage.setItem('token', t), token);
  await page.reload();
  await expect(page.getByText('Dashboard')).toBeVisible();
});
```

## API request

### Before

```typescript
it('creates user', () => {
  cy.request('POST', '/users', { name: 'Ada' }).then((res) => {
    expect(res.status).to.eq(201);
  });
});
```

### After

```typescript
test('creates user', async ({ usersApi }) => {
  const res = await usersApi.create({ name: 'Ada' });
  expect(res.status()).toBe(201);
});
```

## Intercept

### Before

```typescript
cy.intercept('GET', '**/api/users', { fixture: 'users.json' }).as('getUsers');
cy.visit('/users');
cy.wait('@getUsers');
cy.get('[data-cy=user-row]').should('have.length', 2);
```

### After

```typescript
await page.route('**/api/users', async (route) => {
  await route.fulfill({ path: 'src/support/data/users.json' });
});
await page.goto('/users');
await expect(page.getByTestId('user-row')).toHaveCount(2);
```

## Hybrid

### Before

```typescript
cy.request('POST', '/users', { name: 'Ada' }).then((res) => {
  cy.visit(`/users/${res.body.id}`);
  cy.get('h1').should('have.text', 'Ada');
});
```

### After

```typescript
test('api-created user appears in UI', async ({ page, usersApi }) => {
  const res = await usersApi.create({ name: 'Ada' });
  const { id } = await res.json();
  await page.goto(`/users/${id}`);
  await expect(page.getByRole('heading', { level: 1 })).toHaveText('Ada');
});
```

## Existing Cypress POM class

### Before

```typescript
export class LoginPage {
  username = () => cy.get('#username');
  login(user: string, pass: string) {
    this.username().type(user);
    cy.get('#password').type(pass);
    cy.get('button[type=submit]').click();
  }
}
```

### After

```typescript
export class LoginPage {
  private readonly username: Locator;
  private readonly password: Locator;
  private readonly submit: Locator;

  constructor(private readonly page: Page) {
    this.username = page.locator('#username');
    this.password = page.locator('#password');
    this.submit = page.locator('button[type=submit]');
  }

  async login(user: string, pass: string) {
    await this.username.fill(user);
    await this.password.fill(pass);
    await this.submit.click();
  }
}
```
