# Unstructured → POM examples

## Selector soup → page object

### Before

```typescript
test('user can login', async ({ page }) => {
  await page.goto('/login');
  await page.locator('#username').fill('demo');
  await page.locator('#password').fill('pass');
  await page.locator('button[type=submit]').click();
  await expect(page).toHaveURL(/home/);
});
```

### After (harvested locators + POM)

```typescript
// pages/LoginPage.ts
constructor(page: Page) {
  this.username = page.getByLabel('Username');
  this.password = page.getByLabel('Password');
  this.submit = page.getByRole('button', { name: 'Sign in' });
}
async loginAs(user: string, password: string) { ... }

// tests/ui/login.spec.ts
test('user can login', async ({ page, loginPage }) => {
  await page.goto('/login');
  await loginPage.loginAs('demo', 'pass');
  await expect(page).toHaveURL(/home/);
});
```

## Duplicated login → storageState

### Before

```typescript
test.beforeEach(async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Username').fill('demo');
  // ... every file
});
```

### After

```typescript
// global-setup writes .auth/user.json
// config: use: { storageState: '.auth/user.json' }
test('dashboard loads', async ({ page }) => {
  await page.goto('/dashboard');
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
});
```

## Inline API → client + hybrid folder

### Before

```typescript
test('shows created user', async ({ page, request }) => {
  const res = await request.post('/users', { data: { name: 'Ada' } });
  const { id } = await res.json();
  await page.goto(`/users/${id}`);
  await expect(page.locator('h1')).toHaveText('Ada');
});
```

### After

```typescript
test('shows created user', async ({ page, usersApi }) => {
  const res = await usersApi.create({ name: 'Ada' });
  const { id } = await res.json();
  await page.goto(`/users/${id}`);
  await expect(page.getByRole('heading', { level: 1 })).toHaveText('Ada');
});
```

## waitForTimeout → expect

### Before

```typescript
await page.click('text=Save');
await page.waitForTimeout(3000);
await expect(page.locator('.toast')).toBeVisible();
```

### After

```typescript
await page.getByRole('button', { name: 'Save' }).click();
await expect(page.getByRole('status')).toBeVisible();
```
