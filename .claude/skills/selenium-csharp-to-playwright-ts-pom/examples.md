# Before / after examples (C# Selenium → Playwright TS)

## UI page + test

### Before (C# Selenium POM)

```csharp
public class LoginPage
{
    private readonly IWebDriver _driver;
    private readonly By _user = By.Id("username");
    private readonly By _pass = By.Id("password");
    private readonly By _submit = By.CssSelector("button[type=submit]");

    public LoginPage(IWebDriver driver) => _driver = driver;

    public void LoginAs(string user, string password)
    {
        _driver.FindElement(_user).SendKeys(user);
        _driver.FindElement(_pass).SendKeys(password);
        _driver.FindElement(_submit).Click();
    }
}

[Test]
public void ValidUser_CanLogin()
{
    Driver.Navigate().GoToUrl(BaseUrl + "/login");
    new LoginPage(Driver).LoginAs("demo", "pass");
    Assert.That(Driver.Url, Does.Contain("/home"));
}
```

### After (Playwright TypeScript POM)

```typescript
export class LoginPage extends BasePage {
  private readonly user: Locator;
  private readonly pass: Locator;
  private readonly submit: Locator;

  constructor(page: Page) {
    super(page);
    this.user = page.getByLabel('Username');
    this.pass = page.getByLabel('Password');
    this.submit = page.getByRole('button', { name: 'Sign in' });
  }

  async loginAs(user: string, password: string) {
    await this.user.fill(user);
    await this.pass.fill(password);
    await this.submit.click();
  }
}

test('valid user can login', async ({ page, loginPage }) => {
  await page.goto('/login');
  await loginPage.loginAs('demo', 'pass');
  await expect(page).toHaveURL(/.*\/home/);
});
```

## API

### Before (RestSharp)

```csharp
var client = new RestClient(ApiBase);
var request = new RestRequest("/users", Method.Post);
request.AddJsonBody(new { name = "Ada" });
var response = client.Execute(request);
Assert.That((int)response.StatusCode, Is.EqualTo(201));
```

### After (Playwright TS)

```typescript
test('creates user', async ({ usersApi }) => {
  const res = await usersApi.create({ name: 'Ada' });
  expect(res.status()).toBe(201);
});
```

## Hybrid

### Before

```csharp
var id = CreateUserViaApi("Ada");
Driver.Navigate().GoToUrl($"{BaseUrl}/users/{id}");
Assert.That(Driver.FindElement(By.TagName("h1")).Text, Is.EqualTo("Ada"));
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
