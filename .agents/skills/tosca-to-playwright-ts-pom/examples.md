# Tosca → Playwright TS examples

## Module + TestCase (UI)

### Before (Tosca-style steps)

```text
TestCase: Valid_User_Login
  Module: Login
    Username   ActionMode=Input    Value=demo
    Password   ActionMode=Input    Value=pass
    SignIn     ActionMode=Click
  Module: Home
    Header     ActionMode=Verify   Value=Welcome
```

### After

```typescript
// pages/LoginPage.ts — from Module Login
async loginAs(user: string, password: string) {
  await this.username.fill(user);
  await this.password.fill(password);
  await this.signIn.click();
}

// tests/ui/login.spec.ts — from TestCase Valid_User_Login
test('Valid_User_Login', async ({ page, loginPage, homePage }) => {
  await page.goto('/login');
  await loginPage.loginAs('demo', 'pass');
  await expect(homePage.header).toHaveText(/Welcome/);
});
```

## Reusable TestStepBlock

### Before

```text
Reusable TestStepBlock: Navigate_And_Login
  → Open URL
  → Login Module (Input/Click)
```

### After

```typescript
// flows/authenticate.ts
export async function navigateAndLogin(
  page: Page,
  loginPage: LoginPage,
  user: string,
  password: string,
) {
  await page.goto('/login');
  await loginPage.loginAs(user, password);
}
```

## TestCaseDesign data

### Before

```text
TCD: LoginData
  Instance Valid:   user=demo  pass=pass  expect=Welcome
  Instance Invalid: user=bad   pass=bad   expect=Error
```

### After

```typescript
// support/data/login-cases.json
[
  { "name": "Valid", "user": "demo", "pass": "pass", "expect": "Welcome" },
  { "name": "Invalid", "user": "bad", "pass": "bad", "expect": "Error" }
]

for (const row of loginCases) {
  test(`LoginData_${row.name}`, async ({ page, loginPage, homePage }) => {
    await page.goto('/login');
    await loginPage.loginAs(row.user, row.pass);
    await expect(homePage.header).toHaveText(new RegExp(row.expect));
  });
}
```

## API Engine

### Before

```text
API Module: CreateOrder
  POST /orders  body={"item":"Widget"}
  Verify Status = 201
  Buffer OrderId = $.id
```

### After

```typescript
test('CreateOrder', async ({ ordersApi }) => {
  const res = await ordersApi.create({ item: 'Widget' });
  expect(res.status()).toBe(201);
  const { id: orderId } = await res.json();
  expect(orderId).toBeTruthy();
});
```

## Hybrid

### Before

```text
1) API CreateOrder → Buffer OrderId
2) UI Open /orders/{B[OrderId]}
3) Verify title Widget
```

### After

```typescript
test('API_create_then_UI_verify', async ({ page, ordersApi }) => {
  const res = await ordersApi.create({ item: 'Widget' });
  const { id } = await res.json();
  await page.goto(`/orders/${id}`);
  await expect(page.getByRole('heading', { level: 1 })).toHaveText(/Widget/);
});
```

## Buffer mid-flow

### Before

```text
Verify OrderTotal → Buffer Total
API Verify amount equals {B[Total]}
```

### After

```typescript
const total = await orderPage.total.innerText();
const res = await ordersApi.get(orderId);
expect((await res.json()).amount).toBe(total.trim());
```
