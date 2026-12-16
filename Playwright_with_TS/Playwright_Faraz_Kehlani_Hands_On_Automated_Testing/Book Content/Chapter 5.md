# Crafting Scalable Tests with the Fixture System

Testing modern web applications can get complex if every test has to manage its own setup and cleanup.

This is where Playwright’s fixtures come in. Inspired by Python’s pytest framework, fixtures act as ==reusable building blocks== that handle essential resources.

In this chapter, you’ll discover how to use Playwright’s fixture system to its full potential. We’ll start with the built-in fixtures, then move on to creating your own and understanding how fixture scope and life cycle affect your tests. We’ll also cover more advanced topics such as nesting fixtures, integrating them with the page object model, and designing a scalable architecture that keeps your test suite easy to manage.

As such, we will cover the following topics in the chapter:
1. [[#Examining built-in fixtures]]
2. [[#Creating custom fixtures]]
3. [[#Understanding fixture scope and life cycle]]
4. [[#Practical fixture examples]]

## Examining built-in fixtures
Built-in fixtures are handy tools that come ready-to-use with the Playwright Test framework. They are prepackaged helpers that take care of common tasks such as setting up and tearing down browsers, pages, and contexts.

You don’t have to do anything special to use fixtures. They’re available by default. Just declare them as parameters in your test functions, and Playwright will handle the rest.

The core mechanism is **dependency injection.** When you define a test, you list the fixtures you need as parameters in the `test` function. The Playwright test runner sees these parameters, initializes the corresponding objects behind the scenes before your test runs, and then passes them to your test. After the test finishes, it automatically cleans them up.

For example, let’s say you write a test like this:

```Typescript title="example.test.ts"
import { test, expect } from '@playwright/test';

test('my first test', async ({ page }) => {
  await page.goto('https://playwright.dev/');
  await expect(page).toHaveTitle(/Playwright/);
});
```

Here, you never wrote any code to launch a browser or create a new page. The `{ page }` argument tells the test runner, “Hey, I need a fresh browser page for this test.” The runner then performs these steps for you:
1. Sets up: Launches a browser, creates a new browser context, and creates a new page
2. Injects: Passes the page object into your test function
3. Executes: Runs your test code
4. Tears down: Closes the page, the context, and the browser automatically

The following is an overview of the main built-in fixtures, what they do, and how you can use them in your tests. Once you’re familiar with these Playwright fixtures, we’ll look at how you can create your own to handle reusable setup and teardown logic that’s tailored to your testing needs.

### The browser fixture
The `browser` fixture provides a new browser instance (Chromium, Firefox, or WebKit) for the test. The browser instance is launched when the test starts and closed when the test ends. You can use it when you need to control the browser directly, such as launching a new context or managing browser-level settings.

```Typescript title="example.test.ts"
import { test, expect } from '@playwright/test';

test('manage browser-level settings', async ({ browser }) => {
  // Create a new context with custom settings
  const context = await browser.newContext({
    userAgent: 'My Custom User Agent',
    locale: 'fr-FR',
    // other options like timezoneId, colorScheme, etc.
  });

  // Create a page inside this context
  const page = await context.newPage();
  await page.goto('url');

  // Your test actions and assertions here

  await context.close();
});
```

Another `browser` fixture is `browserName`, which is just a string indicating the name of the browser being used (`"chromium", "firefox", or "webkit"`). This is useful for conditional logic based on the browser type.

Here is an example:
```Typescript title="example.test.ts"
import { test } from '@playwright/test';

test('check browser', async ({ browserName }) => {
  if (browserName === "chromium") {
    console.log(`Running on ${browserName}`);
  }
});
```

### The page fixture
The `page` fixture provides a single, isolated browser page (tab) for a test, which is automatically created within a new browser context. It’s ideal for testing individual web pages or user flows, as it comes preconfigured with a context and is closed after the test. This is the most commonly used fixture because most tests interact with a single page.

Here is an example:
```Typescript title="example.test.ts"
import { test, expect } from '@playwright/test';

test('visit page', async ({ page }) => {
  await page.goto('https://www.google.com/');
  await expect(page).toHaveTitle(/Google/);
});
```

In contrast, the `browser` fixture we discussed previously provides a full browser instance (Chromium, Firefox, or WebKit), which gives you control over the entire browser, including the ability to create multiple contexts, manage browser-level settings, or launch multiple pages. But it requires manual context and page creation. Essentially, the `page` fixture is a higherlevel abstraction for simpler, single-page tests, while the browser fixture offers lower-level control for more complex scenarios. The `page` fixture is also automatically configured using the settings defined in your `playwright.config.ts` file, such as default browser type and viewport size (as we discussed in Chapter 1, Quick Setup Refresher), which makes it convenient for most tests.

### The context fixture
The `context` fixture provides a `BrowserContext` object. A context is like an incognito browser profile, with its own cookies and local storage. All pages created within the same context will share these. This is useful for tests where you need to manage login states across multiple tabs.

Here is the example
```Typescript title="example.test.ts"
import { test, expect } from '@playwright/test';

test('should share cookies between pages in the same context', async ({ context }) => {
  // Create two pages within the same context
  const page1 = await context.newPage();
  const page2 = await context.newPage();

  // Set a cookie on page1
  await page1.goto('https://playwright.dev/');
  await page1.context().addCookies([{
    name: 'test_cookie',
    value: 'test_value',
    domain: '.example.com',
    path: '/',
  }]);

  // Navigate to the same domain on page2
  await page2.goto('https://playwright.dev/');

  // Verify that page2 has access to the same cookie
  const cookies = await page2.context().cookies();
  const testCookie = cookies.find(cookie => cookie.name === 'test_cookie');
  expect(testCookie).toBeDefined();
  expect(testCookie.value).toBe('test_value');

  // Clean up
  await page1.close();
  await page2.close();
});
```

### The request Fixture
The `request` fixture gives you an `APIRequestContext` instance for making HTTP requests (such as `GET` or `POST`) to APIs or other endpoints. This fixture is useful for testing APIs or setting up test data via HTTP requests.

Here is an example.
```Typescript title="example.test.ts"
import { test, expect } from '@playwright/test';

test('API request', async ({ request }) => {
  const response = await request.get('https://jsonplaceholder.typicode.com/todos/1');
  expect(response.ok()).toBeTruthy();
```

Built-in fixtures come out of the box, but you can also create custom ones to tailor things perfectly for your application.

## Creating custom fixtures

Q. When to use fixture and when to use setup and teardown methods like beforeEach, afterEach etc?
Q Ask AI to give you simple challenges for you to create custom fixtures.

Without a centralized approach, you might end up writing the same setup steps (such as launching a browser, going to a URL, or logging in) and teardown steps (such as closing the browser) in multiple places, sometimes in every test file or even every single test.

This leads to duplicated code that’s harder to maintain and can create inconsistencies, which, in turn, can cause flaky tests. On top of that, making changes to the setup or teardown later means you’ll need to update it in many different spots. ==That’s where project-level fixtures really shine. They let you share things such as a browser instance across all tests in a given project.==

To set up your own custom fixtures in Playwright, you’ll start by extending the base test object. First, import the base test from `@playwright/test`. Then, use the `test.extend()` method to add your fixtures. Each fixture is just an `async` function that takes in any dependencies along with a `use` callback. This gives you a nice flow: do any setup work first, hand control back to the test with use, and then wrap things up with teardown once the test is finished.

For example, say you have many tests that require a logged-in user. You can define a custom fixture like this:
```Typescript title="myfixture.ts"
// fixtures/auth.ts
import { test as base } from '@playwright/test';

export const test = base.extend<{ loggedInPage: Page }>({
  loggedInPage: async ({ page }, use) => {
    // --- Setup: Log the user in ---
    await page.goto('https://www.saucedemo.com/');
    await page.getByPlaceholder('Username').fill('standard_user');
    await page.getByPlaceholder('Password').fill('secret_sauce');
    await page.getByRole('button', { name: 'Login' }).click();
    await page.waitForURL('https://www.saucedemo.com/inventory.html');
    
    console.log('User logged in!');

    // Provide the logged-in page to the test
    await use(page);

    // --- Teardown ---
    // Example: Log out if needed
    // await page.click('#logout-button');
    console.log('Test finished, loggedInPage fixture torn down.');
  },
});
```

Notice how we pass the fixture’s value to the `use` callback using `await use(value)`, which hands over the resource to the test for execution. At the end of the script, you can implement the teardown logic after the `use` call to clean up resources. This ensures test isolation and prevents side effects such as lingering data or open connections.

Now, you can use the fixture in your code:
```Typescript title="example.test.ts"
import { test } from '../fixtures/auth';
import { expect } from '@playwright/test';

test('should display shopping cart after login', async ({ loggedInPage }) => {
  const cartLink = loggedInPage.locator('.shopping_cart_link');
  await expect(cartLink).toBeVisible();
});
```
Using fixtures this way comes with lots of benefits:
- The login logic is defined once, so each test can focus on what it’s actually testing
- You can use the same fixture across many tests without repeating code
- Each test gets its own fresh `loggedInPage` fixture (default is test scope), which helps prevent one test from accidentally affecting another
- Setup and teardown behave the same way everywhere, which helps keep your tests reliable (we’ll go over this in the Fixture life cycle section)

If you need to reuse the same logged-in page across tests within a worker, consider defining your fixture with the `scope: 'worker'` option. This ensures the page is created once per worker and shared across its tests. For more details, see the Playwright docs on worker-scoped fixtures
https://playwright.dev/docs/test-fixtures#worker-scoped-fixtures

So far, we’ve looked at what fixtures are, how to use the built-in ones, and how to create your own for custom setups. But knowing what a fixture does is only half the story. To really use them effectively, you also need to understand how long they live, when they’re created, and when they’re torn down.

## Understanding fixture scope and life cycle

Fixture scope and life cycle concepts define the boundaries of a fixture’s existence: whether it’s spun up fresh for every test, or reused across multiple tests in the same worker. Getting this right can mean the difference between a slow, flaky suite and one that runs smoothly at scale.

A fixture’s scope defines how long its resource stays active and how it’s shared across tests during a run.
Playwright offers two fixture scopes, `test` and `worker`, each designed for different scenarios:

1. Test: The test scope is the default and provides the strongest isolation. A fixture with test scope is created and cleaned up for each individual test, so every test gets a brand-new instance of the resource. Eg `page` fixture. The trade-off is performance: creating and tearing down resources for every test can slow things down, especially in larger test suites.
2. Worker: The worker scope offers a middle ground between isolation and performance. A fixture with worker scope is created once per worker process and then shared across all tests running in that worker. A worker in Playwright is a single Node.js process that runs multiple tests in sequence, and you can run multiple workers in parallel (using the -- workers option) to speed things up.The built-in `browser` fixture is worker-scoped

Fixture life cycle
The fixture life cycle describes the journey a fixture goes through during test execution: its setup, use, and cleanup. Playwright takes care of these steps automatically, so resources such as browsers, pages, or custom objects are managed efficiently:

![[Pasted image 20261207170019.png]]

## Practical fixture examples
we’ll walk through practical examples that demonstrate how to apply fixtures in real-world testing scenarios. We’ll explore how to chain fixtures together for a logged-in workflow, detect broken images automatically, and capture console logs right at page load.

### 1. Creating a page object fixture that depends on a logged-in user fixture

As we have learned, fixtures act like helpers that automatically provide reusable objects (including page objects) to your tests. Without fixtures, you’d have to manually create and initialize your page objects inside every single test. That works for small projects, but quickly becomes repetitive and hard to maintain. Fixtures solve this problem by letting you define page objects once and then injecting them into any test that needs them. This combination (POM for structure and fixtures for automation) gives you easyto-maintain test suites.

```Typescript title="LoginPage.ts"
// pages/LoginPage.ts
import { Page, Locator } from '@playwright/test';
export class LoginPage {
 private readonly page: Page;
 private readonly usernameInput: Locator;
 private readonly passwordInput: Locator;
 private readonly submitButton: Locator;
 constructor(page: Page) {
 this.page = page;
 this.usernameInput = page.getByPlaceholder('Username');
 this.passwordInput = page.getByPlaceholder('Password');
 this.submitButton = page.getByRole('button', { name: 'Login'
 }
 async navigate() {
 await this.page.goto('https://www.saucedemo.com/');
 }
 async login(username: string, password: string) {
 await this.usernameInput.fill(username);
 await this.passwordInput.fill(password);
 await this.submitButton.click();
 }
 }
```
Here, the class encapsulates all the details of how the login page works. Tests don’t care about locators or which button submits the form: they just call `loginPage.login('user', 'pass')`.

Then, they create a fixture for it:
```Typescript title="fixures/login.fixture.ts"
import { test as base } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
export const test = base.extend({
 loginPage: async ({ page }, use) => {
 const loginPage = new LoginPage(page);
 await loginPage.navigate();
 await use(loginPage);
 },
});
export { expect } from '@playwright/test';
```

This fixture ensures that any test that declares `loginPage` as a dependency will automatically get an initialized `LoginPage` instance. You don’t need to repeat setup logic across multiple tests:

```Typescript title=" tests/dashboard.spec.ts"
// tests/dashboard.spec.ts
import { test, expect } from '../fixtures/login.fixture';
test('login test', async ({ loginPage }) => {
 await loginPage.login('standard_user', 'secret_sauce');
 await expect(loginPage.page).toHaveURL('https://www.saucedemo.c
})
```

## Building a fixture to test for broken images
To help lock in your understanding of fixtures, let’s build one that checks a page for any images that might be causing issues. This test is designed to fail because the target website (https://withbugs.practicesoftwaretesting.com/#/) intentionally contains broken images. The test output will clearly report the URL of the broken image and its HTTP status, which confirms that our new fixture is working perfectly.

```Typescript title="image-validator.fixture.ts"
// fixtures/image-validator.fixture.ts
import { test as base, expect } from '@playwright/test';
/**
* Provides a function to check for broken images by examining src
* attributes, HTTP status codes, and image content validity.
*/

export const test = base.extend({
 imageValidator: async ({ page }, use) => {
 const validateImages = async () => {
 const allImages = await page.locator('img').all();
 const brokenImages = [];
 for (const img of allImages) {
 const src = await img.getAttribute('src');
 if (!src) {
 brokenImages.push({
 src: 'Missing src attribute',
 status: 'N/A'
 });
 continue;
 }
 const absoluteSrc = new URL(src, page.url()).href;

 try {
 const response = await page.request.get(absoluteSrc);
 if (!response.ok()) {
 brokenImages.push({
 src: absoluteSrc,
 status: response.status()
 });
 } else {
 const isCorrupted = await img.evaluate(image => image
 if (isCorrupted) {
 brokenImages.push({
 src: absoluteSrc,
 status: 'OK but corrupted (naturalWidth is 0)'
 });
 }
 }
 } catch (error) {
 brokenImages.push({
 src: absoluteSrc,
 status: `Error: ${error.message}`
 });
 }
 }
 const errorMessage = `Found ${brokenImages.length} broken`;
	expect(brokenImages, errorMessage).toEqual([]);
 };
 await use(validateImages);
 },
});
```

This fixture contains a validateImages() function that handles the main
logic for checking images on a page. It starts by locating all <img> elements
with a locator, then goes through each one to verify its validity.
For every image, it first checks whether the src attribute is missing. If it is,
the image is logged as broken. If a src attribute is present, the function
builds an absolute URL and sends a network request to confirm the response
status. Any unsuccessful responses (such as 404) mark the image as broken.

```
Keep in mind that this code checks each image sequentially
(one after another). This means that if a page has many
images (say, hundreds), the test will take longer to finish,
since each image validation must complete before the next
one starts. For pages with many images, you could improve
performance by running image checks in parallel using the
Promise.all() method. Feel free to check out this resource if
you wish to delve deeper:
http://mdn.io/Promise/all.
```

Even when the network request succeeds, the fixture performs an additional
check in the browser: it inspects the image’s `naturalWidth` property. A value
of `0` means the image content is invalid and therefore treated as broken.
All detected issues are collected in an array. If the array isn’t empty, the test
fails and provides a clear error message listing each broken image.

### Creating a fixture to check for console logs on page load
```Typescript title="console.fixture.ts"
// fixtures/console.fixture.ts
import { test as base, expect } from '@playwright/test';

/**
* Checks for console logs on page load
*/
export const test = base.extend({
  noConsoleErrors: async ({ page }, use) => {
    const consoleErrors = [];

    // Set up a listener for the 'console' event.
    page.on('console', msg => {
      // Check if the message type is 'error'.
      if (msg.type() === 'error') {
        consoleErrors.push('\n' + msg.text());
      }
    });

    // Use the fixture in the test. The test code will run here.
    await use();

    // After the test, assert that no console errors were logged.
    // This part is the "teardown" of the fixture.
    expect(consoleErrors, `Unexpected console errors: ${consoleErrors.join()}`).toHaveLength(0);
  },
});
```

By wrapping the base test with `base.extend()`, we are introducing a new fixture (`noConsoleErrors`) that integrates automatically into the test life cycle. This means that any test using test from this file will automatically benefit from console error monitoring without needing to write extra code in every test file.

Inside the fixture, Playwright attaches an event listener to the page object that listens for `console` events emitted by the browser. Each time a `console` message is logged, the fixture checks whether the message type is error. If it is, the message text is pushed into an array called consoleErrors(). This effectively collects all JavaScript errors that appear in the page’s console while the test is running

We can use this fixture like this: