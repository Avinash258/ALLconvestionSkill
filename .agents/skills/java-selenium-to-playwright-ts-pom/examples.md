# Before / after examples

## UI page + test

### Before (Java Selenium POM)

```java
public class LoginPage {
    private final WebDriver driver;
    private final By user = By.id("username");
    private final By pass = By.id("password");
    private final By submit = By.cssSelector("button[type=submit]");

    public LoginPage(WebDriver driver) { this.driver = driver; }

    public void loginAs(String user, String password) {
        driver.findElement(this.user).sendKeys(user);
        driver.findElement(this.pass).sendKeys(password);
        driver.findElement(this.submit).click();
    }
}

@Test
public void validUserCanLogin() {
    driver.get(baseUrl + "/login");
    new LoginPage(driver).loginAs("demo", "pass");
    Assert.assertTrue(driver.getCurrentUrl().contains("/home"));
}
```

### After (Playwright TS POM)

```typescript
// pages/LoginPage.ts
export class LoginPage extends BasePage {
  private readonly user: Locator;
  private readonly pass: Locator;
  private readonly submit: Locator;

  constructor(page: Page) {
    super(page);
    this.user = page.locator('#username');
    this.pass = page.locator('#password');
    this.submit = page.locator('button[type=submit]');
  }

  async loginAs(user: string, password: string) {
    await this.user.fill(user);
    await this.pass.fill(password);
    await this.submit.click();
  }
}

// tests/ui/login.spec.ts
test('valid user can login', async ({ page, loginPage }) => {
  await page.goto('/login');
  await loginPage.loginAs('demo', 'pass');
  await expect(page).toHaveURL(/.*\/home/);
});
```

## API test

### Before (RestAssured)

```java
@Test
public void createUserReturns201() {
    given()
        .baseUri(apiBase)
        .body("{\"name\":\"Ada\"}")
        .contentType(ContentType.JSON)
    .when()
        .post("/users")
    .then()
        .statusCode(201);
}
```

### After (Playwright request)

```typescript
test('create user returns 201', async ({ usersApi }) => {
  const response = await usersApi.create({ name: 'Ada' });
  expect(response.status()).toBe(201);
});
```

## Hybrid

### Before

```java
String id = createUserViaApi("Ada");
driver.get(baseUrl + "/users/" + id);
Assert.assertEquals(driver.findElement(By.tagName("h1")).getText(), "Ada");
```

### After

```typescript
test('api-created user appears in UI', async ({ page, usersApi }) => {
  const created = await usersApi.create({ name: 'Ada' });
  const body = await created.json();
  await page.goto(`/users/${body.id}`);
  await expect(page.getByRole('heading', { level: 1 })).toHaveText('Ada');
});
```

## PageFactory → locators

### Before

```java
public class HomePage {
    @FindBy(css = ".logout")
    private WebElement logout;

    public HomePage(WebDriver driver) {
        PageFactory.initElements(driver, this);
    }

    public void logout() { logout.click(); }
}
```

### After

```typescript
export class HomePage extends BasePage {
  private readonly logout: Locator;

  constructor(page: Page) {
    super(page);
    this.logout = page.locator('.logout');
  }

  async logout(): Promise<void> {
    await this.logout.click();
  }
}
```

## Selenide snippet

### Before

```java
open("/login");
$("#username").setValue("demo");
$("#password").setValue("pass");
$("button[type=submit]").click();
$("h1").shouldHave(text("Home"));
```

### After

```typescript
await page.goto('/login');
await page.locator('#username').fill('demo');
await page.locator('#password').fill('pass');
await page.locator('button[type=submit]').click();
await expect(page.locator('h1')).toHaveText('Home');
// Prefer extracting LoginPage + HomePage for real suites
```
